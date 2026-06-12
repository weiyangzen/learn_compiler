# Research: sources/linux/scripts/faddr2line

## Purpose
`faddr2line` translates Linux stack dump `function+offset[/size]` entries into source locations, including inline call chains. It handles KASLR-style function-relative addresses better than direct `addr2line` use.

## Important APIs/data structures
- `run_readelf()` captures file headers, section headers, and symbols.
- `check_vmlinux()` distinguishes executable/DYN vmlinux from relocatable objects.
- `run_addr2line()` invokes GNU/LLVM addr2line, using a persistent coprocess for vmlinux.
- `__faddr2line()` resolves a function-offset entry, disambiguates duplicate symbols by size, computes the absolute address, and prints source output.
- `--list` prints nearby source lines for each resolved location.

## Control flow
The script validates tools and arguments, reads ELF metadata, requires `.debug_info`, initializes addr2line behavior, discovers a source-directory prefix through `start_kernel`, then processes each requested `func+offset`. If the first pass finds no match, it repeats with warnings enabled.

## Dependencies
It depends on Bash, `readelf`, `addr2line`, `awk`, `grep`, `sed`, sorted symbol output, and debug info in the object. `LLVM` and `CROSS_COMPILE` environment variables adjust tool names.

## Integration points
It is a developer/debugging helper used with vmlinux or object files from kernel builds. Its inputs mirror function-offset strings printed in kernel traces.

## Risks
Symbol size is inferred from sorted symbols because kallsyms sizes differ from ELF sizes. Duplicate names without size can produce multiple outputs. The source-prefix heuristic assumes `start_kernel()` lives in `init/main.c`.

## Test/build signals
Signals include correct output for known stack trace entries, inline chain preservation, duplicate symbol filtering when `/size` is supplied, and clear failure if `CONFIG_DEBUG_INFO` is absent.
