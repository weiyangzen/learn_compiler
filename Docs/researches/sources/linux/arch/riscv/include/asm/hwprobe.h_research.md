# Research: sources/linux/arch/riscv/include/asm/hwprobe.h

## Purpose
This header provides CPU feature discovery and capability plumbing for the RISC-V Linux port, with its visible interface centered on `riscv_hwprobe_key_is_valid`, `hwprobe_key_is_bitmask`, `riscv_hwprobe_pair_cmp`, `riscv_hwprobe_register_async_probe`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `riscv_hwprobe_key_is_valid`, `hwprobe_key_is_bitmask`, `riscv_hwprobe_pair_cmp`, `riscv_hwprobe_register_async_probe`, `riscv_hwprobe_complete_async_probe`.
- Important data shapes include structs `struct riscv_hwprobe`.
- Notable macros/constants: `_ASM_HWPROBE_H`, `RISCV_HWPROBE_MAX_KEY`.

## Control Flow
This file exposes behavior through helpers such as `riscv_hwprobe_key_is_valid`, `hwprobe_key_is_bitmask`, `riscv_hwprobe_pair_cmp`, `riscv_hwprobe_register_async_probe`, `riscv_hwprobe_complete_async_probe`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_HWPROBE_H, ifdef  CONFIG_MMU.

## Dependencies
- Direct includes: `uapi/asm/hwprobe.h`.
- Important build-time gates: `CONFIG_MMU`.

## Integration Points
Integration happens through callers of `riscv_hwprobe_key_is_valid`, `hwprobe_key_is_bitmask`, `riscv_hwprobe_pair_cmp`, `riscv_hwprobe_register_async_probe`, `riscv_hwprobe_complete_async_probe`; neighbor headers such as `uapi/asm/hwprobe.h`; type contracts like `struct riscv_hwprobe`. In practice this places the file inside the RISC-V CPU feature discovery and capability plumbing layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_MMU`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `riscv_hwprobe_key_is_valid`, `hwprobe_key_is_bitmask`, `riscv_hwprobe_pair_cmp`, `riscv_hwprobe_register_async_probe`, `riscv_hwprobe_complete_async_probe`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
