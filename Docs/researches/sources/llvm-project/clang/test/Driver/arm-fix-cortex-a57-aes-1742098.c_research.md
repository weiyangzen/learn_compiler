# Research: sources/llvm-project/clang/test/Driver/arm-fix-cortex-a57-aes-1742098.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-fix-cortex-a57-aes-1742098.c`
Purpose: confirms that both `-mfix-cortex-a57-aes-1742098` and the aliased `-mfix-cortex-a72-aes-1655431` map to the same `+fix-cortex-a57-aes-1742098` target feature, with explicit on/off and unspecified cases. Study note: comments make clear this only checks driver forwarding, not backend auto-enable for affected CPUs.
