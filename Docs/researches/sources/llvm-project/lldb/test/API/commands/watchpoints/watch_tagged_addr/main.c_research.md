# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/watch_tagged_addr/main.c

## Purpose
This C inferior creates a tagged and pointer-authenticated pointer to a global so LLDB can test watchpoints across tagged-address accesses.

## Important APIs/Data Structures
Important data are `uint32_t global_var` and local `uint32_t *tagged_ptr`. `main` contains inline AArch64 PAC assembly instructions `pacdza` and `autdza`.

## Control Flow
`main` forms `tagged_ptr` by OR-ing bit 62 into `&global_var`, signs it with `pacdza`, reaches a marked breakpoint, increments `global_var` directly, authenticates `tagged_ptr` with `autdza`, then increments `global_var` through the tagged pointer.

## Dependencies
Depends on `stdint.h`, AArch64 pointer-authentication instruction support, and the makefile's `-march=armv8.3-a` flag.

## Integration Points
Driven by `TestWatchTaggedAddress.py`, which watches either `global_var` or the expression `tagged_ptr` and expects both direct and tagged-pointer writes to hit.

## Risks
- Inline assembly is AArch64-specific.
- The tagging scheme and PAC behavior must match the target runtime.
- Moving declaration or breakpoint comments breaks Python line discovery.

## Test and Build Signals
- C compilation succeeds on a compatible AArch64 toolchain.
- LLDB reports watchpoint hits for both direct and tagged-pointer writes.
