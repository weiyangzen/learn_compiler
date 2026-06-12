# Research: sources/linux/arch/riscv/include/asm/vendor_extensions.h

## Purpose
Declares vendor-specific RISC-V extension metadata used to specialize behavior for `vendor_extensions.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `__riscv_isa_vendor_extension_available`, `riscv_has_vendor_extension_likely`, `riscv_has_vendor_extension_unlikely`, `riscv_cpu_has_vendor_extension_likely`, `riscv_cpu_has_vendor_extension_unlikely`.
- Key types or ABI containers include `struct riscv_isavendorinfo`, `struct riscv_isa_vendor_ext_data_list`, `struct riscv_isa_ext_data`.
- Notable constants or macros include `_ASM_VENDOR_EXTENSIONS_H`, `RISCV_ISA_VENDOR_EXT_MAX`, `RISCV_VENDOR_EXT_ALTERNATIVES_BASE`, `VENDOR_EXT_ALL_CPUS`, `riscv_cpu_isa_vendor_extension_available`, `riscv_isa_vendor_extension_available`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `__riscv_isa_vendor_extension_available`, `riscv_has_vendor_extension_likely`, `riscv_has_vendor_extension_unlikely`, `riscv_cpu_has_vendor_extension_likely`, `riscv_cpu_has_vendor_extension_unlikely` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_RISCV_ISA_VENDOR_EXT`, `CONFIG_RISCV_ALTERNATIVE` select variants.

## Dependencies
- Explicit includes: `asm/cpufeature.h`, `linux/array_size.h`, `linux/types.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_ISA_VENDOR_EXT`, `CONFIG_RISCV_ALTERNATIVE`.

## Integration Points
Feeds the vendor-extension plumbing used by errata patching, feature discovery, and hwprobe reporting. The neighboring `alternative.c`, vendor extension code, and user-visible feature export paths consume it.

## Risks
Vendor extension wiring is easy to get wrong because ids, bit assignments, and errata applicability must all match hardware precisely. A mistake can expose nonexistent features or skip mandatory workarounds.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_RISCV_ISA_VENDOR_EXT`, `CONFIG_RISCV_ALTERNATIVE` is enabled and the corresponding RISC-V code paths are compiled or exercised.
