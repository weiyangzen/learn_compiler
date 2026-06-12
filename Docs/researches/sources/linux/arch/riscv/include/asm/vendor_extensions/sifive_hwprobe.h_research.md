# Research: sources/linux/arch/riscv/include/asm/vendor_extensions/sifive_hwprobe.h

## Purpose
Declares vendor-specific RISC-V extension metadata used to specialize behavior for `sifive_hwprobe.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `hwprobe_isa_vendor_ext_sifive_0`.
- Key types or ABI containers include `struct riscv_hwprobe`, `struct cpumask`.
- Notable constants or macros include `_ASM_RISCV_VENDOR_EXTENSIONS_SIFIVE_HWPROBE_H`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `hwprobe_isa_vendor_ext_sifive_0` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_RISCV_ISA_VENDOR_EXT_SIFIVE` select variants.

## Dependencies
- Explicit includes: `linux/cpumask.h`, `uapi/asm/hwprobe.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_ISA_VENDOR_EXT_SIFIVE`.

## Integration Points
Feeds the vendor-extension plumbing used by errata patching, feature discovery, and hwprobe reporting. The neighboring `alternative.c`, vendor extension code, and user-visible feature export paths consume it.

## Risks
Vendor extension wiring is easy to get wrong because ids, bit assignments, and errata applicability must all match hardware precisely. A mistake can expose nonexistent features or skip mandatory workarounds.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_RISCV_ISA_VENDOR_EXT_SIFIVE` is enabled and the corresponding RISC-V code paths are compiled or exercised.
