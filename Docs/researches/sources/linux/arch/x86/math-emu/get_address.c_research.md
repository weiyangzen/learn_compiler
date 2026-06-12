# Research: sources/linux/arch/x86/math-emu/get_address.c

## Purpose
Decodes effective addresses for FPU memory operands under 16-bit, 32-bit, VM86, and segmented protected-mode addressing rules.

## Important APIs/Data Structures
The exported entry points are `FPU_get_address()` and `FPU_get_address_16()`. Important helpers and data include `sib()` for 32-bit SIB decoding, `vm86_segment()`, `pm_address()`, the register-offset tables for `pt_regs`/VM86 state, and `struct address`/`fpu_addr_modes`.

## Control Flow
The decoders parse `modrm`, optionally consume SIB/displacement bytes from the instruction stream, compute the logical offset from saved general registers, and then map that offset through flat, VM86-segmented, or protected-segment rules. In protected modes `pm_address()` also computes `access_limit` and enforces execute-only/write-protect constraints.

## Dependencies
Depends on Linux saved-register layouts, VM86 register structures, user-memory fetch helpers, descriptor access from `fpu_system.h`, and exception/reporting support.

## Integration Points
`fpu_entry.c` uses these helpers whenever the modrm form addresses memory. The resulting `access_limit` is then consumed by `load_store.c` and inline memory-arithmetic paths to validate operand size.

## Risks
This code has to emulate historical x86 segmentation correctly, including expand-down segments and segment-override defaults. Bugs here can turn a numeric-emulation feature into an arbitrary user-memory access bug or spurious SIGSEGV source.

## Test/Build Signals
No dedicated tests are present. Internal error codes `0x130` through `0x133` are the local runtime-debug signals for impossible address-decoder states.
