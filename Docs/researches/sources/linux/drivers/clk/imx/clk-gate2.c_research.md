# Research: sources/linux/drivers/clk/imx/clk-gate2.c

## Purpose
Provides the second-generation i.MX gate helper that supports multi-bit CGR encodings and optional shared reference counting for gates that are physically common to several logical clocks.

## Important APIs/Data Structures
`struct clk_gate2` stores register, bit offset, encoded enable value/mask, flags, lock, and optional `share_count`. The exported constructor is `clk_hw_register_gate2()`.

## Control Flow
Enable/disable take the shared lock, update `share_count` if present, and only touch hardware when the transition crosses zero. Hardware writes clear the CGR field then optionally insert `cgr_val`; `is_enabled` and `disable_unused` inspect the encoded field value.

## Dependencies
Depends on MMIO, shared or caller-provided spinlocks, and common clock registration.

## Integration Points
Used broadly by i.MX SoC drivers for CGR registers that use two-bit or otherwise encoded gate states rather than a single enable bit.

## Risks
The `flags` member is stored but not interpreted locally, so any expected special handling must happen elsewhere. Shared counts are manual and can underflow or become imbalanced if consumers misuse prepare/enable semantics.

## Test/Build Signals
Exported GPL symbol is the build signal. Runtime indicators are correct handling of shared gates and proper disable-unused behavior without disturbing still-referenced hardware.
