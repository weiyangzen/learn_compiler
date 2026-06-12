# Research: sources/linux/tools/arch/riscv/include/asm/vdso/processor.h

## Purpose
This VDSO-facing header defines `cpu_relax()` for RISC-V. It provides a spin-wait hint sequence usable from non-assembler code.

## Important APIs/Data Structures
- `cpu_relax()` is a static inline function available outside `__ASSEMBLER__`.
- When `__riscv_muldiv` is available, it first issues a divide-by-zero instruction as a long-latency stall.
- If `CONFIG_TOOLCHAIN_HAS_ZIHINTPAUSE` is defined, it emits `pause`; otherwise it emits the raw pause instruction encoding `.4byte 0x100000F`.
- It ends with a compiler `barrier()`.

## Control Flow
At runtime, `cpu_relax()` executes the configured hint/stall sequence and then prevents compiler reordering. Compile-time branches select whether the toolchain can assemble `pause` directly.

## Dependencies
It includes `<asm-generic/barrier.h>` for `barrier()`. It depends on RISC-V compiler feature macros and the optional toolchain capability config.

## Integration Points
VDSO code and spin-wait loops use `cpu_relax()` to reduce busy-wait cost or instruction retirement while polling.

## Risks
The fallback raw instruction encoding must remain correct for the pause hint. The divide stall is guarded by `__riscv_muldiv`; using it where unsupported would be invalid. Behavior is a hint, not a sleep primitive.

## Test/Build Signals
Successful VDSO/tool builds with and without `CONFIG_TOOLCHAIN_HAS_ZIHINTPAUSE` are expected. Disassembly should show `pause` or `.4byte 0x100000f` plus any configured divide stall.
