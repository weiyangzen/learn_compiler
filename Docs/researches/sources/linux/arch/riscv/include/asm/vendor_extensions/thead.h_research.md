# Research: sources/linux/arch/riscv/include/asm/vendor_extensions/thead.h

## Purpose
Declares vendor-specific RISC-V extension metadata used to specialize behavior for `thead.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `disable_xtheadvector`.
- Key types or ABI containers include `struct riscv_isa_vendor_ext_data_list`.
- Notable constants or macros include `_ASM_RISCV_VENDOR_EXTENSIONS_THEAD_H`, `RISCV_ISA_VENDOR_EXT_XTHEADVECTOR`, `THEAD_VSETVLI_T4X0E8M8D1`, `THEAD_VSB_V_V0T0`, `THEAD_VSB_V_V8T0`, `THEAD_VSB_V_V16T0`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `disable_xtheadvector` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_RISCV_ISA_VENDOR_EXT_THEAD` select variants.

## Dependencies
- Explicit includes: `asm/vendor_extensions.h`, `linux/types.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_ISA_VENDOR_EXT_THEAD`.

## Integration Points
Feeds the vendor-extension plumbing used by errata patching, feature discovery, and hwprobe reporting. The neighboring `alternative.c`, vendor extension code, and user-visible feature export paths consume it.

## Risks
Vendor extension wiring is easy to get wrong because ids, bit assignments, and errata applicability must all match hardware precisely. A mistake can expose nonexistent features or skip mandatory workarounds.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_RISCV_ISA_VENDOR_EXT_THEAD` is enabled and the corresponding RISC-V code paths are compiled or exercised.
