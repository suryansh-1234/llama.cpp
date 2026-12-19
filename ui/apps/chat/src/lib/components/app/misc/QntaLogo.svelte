<script lang="ts">
        interface Props {
                class?: string;
                style?: string;
        }

        let { class: className = '', style = '' }: Props = $props();
</script>

<img
        src="/qntalm-logo.png"
        alt=""
        aria-hidden="true"
        class={className}
        {style}
/>
