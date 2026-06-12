# Research: sources/linux/arch/riscv/kernel/vendor_extensions/thead.c

## Purpose
Defines the T-Head vendor extension table and provides a helper to globally disable `xtheadvector` after discovery.

## Important APIs/Data Structures
- `riscv_isa_vendor_ext_thead[]`: single-entry descriptor array for `xtheadvector`.
- `riscv_isa_vendor_ext_list_thead`: exported vendor descriptor.
- `disable_xtheadvector(void)`: clears the extension bit from all per-hart bitmaps and the all-harts bitmap.

## Control Flow
- Static descriptor setup supplies data for common registry code.
- `disable_xtheadvector()` iterates `for_each_possible_cpu(cpu)` and clears the bit in every per-hart bitmap, then clears the aggregate bit.

## Dependencies
- Common vendor-extension and cpufeature headers.
- CPU iteration support from `linux/cpumask.h`.

## Integration Points
- Common vendor registry and hwprobe reporting consume `riscv_isa_vendor_ext_list_thead`.
- `disable_xtheadvector()` is an explicit policy hook for later code to revoke this extension after initial population.

## Risks
- Global bitmap mutation is coarse: callers must ensure disabling the extension system-wide is intentional.
- Per-hart and aggregate bitmap updates must stay synchronized or queries may disagree across code paths.

## Test/Build Signals
- Built with `CONFIG_RISCV_ISA_VENDOR_EXT_THEAD`.
- No local test harness exists; successful runtime revocation depends on callers exercising `disable_xtheadvector()` correctly.
