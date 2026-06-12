# Research: sources/linux/arch/riscv/include/asm/module.h

## Purpose
Describes RISC-V module loader relocation support, especially GOT/PLT bookkeeping, emitted entry layouts, and section-discovery helpers.

## Important APIs/Data Structures
- Callable helpers and entry points include `module_emit_got_entry`, `module_emit_plt_entry`, `emit_got_entry`, `emit_plt_entry`, `get_got_plt_idx`.
- Key types or ABI containers include `struct module`, `struct mod_section`, `struct mod_arch_specific`, `struct got_entry`, `struct plt_entry`.
- Notable constants or macros include `_ASM_RISCV_MODULE_H`, `OPC_AUIPC`, `OPC_LD`, `OPC_JALR`, `REG_T0`, `REG_T1`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `module_emit_got_entry`, `module_emit_plt_entry`, `emit_got_entry`, `emit_plt_entry`, `get_got_plt_idx` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_MODULE_SECTIONS` select variants.

## Dependencies
- Explicit includes: `asm-generic/module.h`, `linux/elf.h`.
- Compile-time behavior is gated by `CONFIG_MODULE_SECTIONS`.

## Integration Points
Consumed by neighboring `arch/riscv` code that needs `module.h`-specific architecture definitions.

## Risks
The risk profile is architecture drift: if `module.h` stops matching the code that consumes it, behavior fails in ways that are often configuration-specific and difficult to detect early.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_MODULE_SECTIONS` is enabled and the corresponding RISC-V code paths are compiled or exercised.
