# Research: sources/linux/arch/riscv/lib/Makefile

## Purpose
Declares which RISC-V architecture helper objects are built into the arch library and which ones are gated by MMU, ISA, KASAN, 64-bit, or error-injection configuration.

## Important APIs/data structures
- `lib-y` entries for always-linked routines such as `delay.o`, `memcpy.o`, `memset.o`, `memmove.o`, and `csum.o`.
- Conditional `lib-*` and `obj-*` lines for `uaccess`, `uaccess_vector`, `tishift`, `clear_page`, `riscv_v_helpers`, and `error-inject`.

## Control flow
- This is a build description rather than runtime code.
- String helpers are omitted when generic/software-tag KASAN is enabled.
- Vector usercopy and helpers only build when MMU and/or vector ISA support are enabled.

## Dependencies
- Kbuild conditionals such as `CONFIG_MMU`, `CONFIG_64BIT`, `CONFIG_RISCV_ISA_V`, `CONFIG_RISCV_ISA_ZICBOZ`, and `CONFIG_FUNCTION_ERROR_INJECTION`.

## Integration points
- Controls whether the corresponding assembly/C helpers are available to the rest of the architecture and kernel core.

## Risks
- Mis-gating here can create unresolved symbols or silently route the kernel onto slower generic implementations.
- KASAN exclusions around string routines are policy-significant because sanitizer instrumentation changes semantics/performance.

## Test/build signals
- Primary signal is object inclusion in the arch library under the expected configuration matrix.
- Configuration changes that toggle MMU, vector ISA, or Zicboz should alter the built object set predictably.
