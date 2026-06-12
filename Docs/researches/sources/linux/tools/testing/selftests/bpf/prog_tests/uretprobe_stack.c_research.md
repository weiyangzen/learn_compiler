# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/uretprobe_stack.c

## Purpose
This file validates user stack traces captured by entry uprobes, return uprobes, and USDT probes across a controlled nested call chain.

## Important APIs/data structures
The test entry point is the weak sectioned function `test_uretprobe_stack()`. It uses generated `uretprobe_stack.skel.h`, SDT macros, target functions `target_1()` through `target_4()`, linker-provided section boundaries, `struct range`, and `validate_stack()` to compare captured instruction pointers against expected function ranges.

## Control flow
The target functions are placed in custom sections so userspace can compute address ranges for each function. `target_1()` recurses once, calls through `target_2()` and `target_3()` to `target_4()`, and `target_4()` emits a USDT probe and returns 42. The test loads and attaches the skeleton, triggers `target_1(0)`, then validates BSS-captured stacks for entry probes on each target, the USDT probe, and selected return probes. `validate_stack()` checks stack length and verifies the most recent expected entries fall within the supplied ranges.

## Dependencies
Dependencies include generated skeleton support, linker section start/stop symbols, SDT/USDT support, stable non-inlined weak target functions, and user stack capture support in the kernel.

## Integration points
The file integrates BPF-side stack capture with userspace address-range validation. The custom sections are the bridge that lets userspace map raw instruction pointers back to expected target functions without symbol lookup.

## Risks
Compiler/linker changes that inline, fold, reorder, or omit custom sections can break range assumptions. User stack traces can vary by architecture, unwinder behavior, frame pointers, and optimization. The validation checks only selected suffix entries, not every frame.

## Test/build signals
Pass requires successful skeleton load/attach, trigger return `43`, positive stack lengths, enough frames for each expected chain, and all checked instruction pointers within the expected caller/target ranges.
