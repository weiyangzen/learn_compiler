# Research: sources/linux/drivers/clk/hisilicon/clk-hi3660-stub.c

## Purpose
This file implements a mailbox-backed stub clock provider for Hi3660 frequency domains that are ultimately controlled by firmware running on LPM3. It exposes software-visible clocks for CPU clusters, GPU, and DDR without programming hardware registers directly.

## Important APIs/Data Structures
- `struct hi3660_stub_clk_chan` wraps the mailbox client and channel.
- `struct hi3660_stub_clk` stores clock ID, command word, message buffer, and cached rate.
- `DEFINE_CLK_STUB` populates the static `hi3660_stub_clks` array with IDs, mailbox commands, and clock names.
- Main entry points are `hi3660_stub_clk_probe()` and the custom clock ops in `hi3660_stub_clk_ops`.

## Control Flow
- Probe requests mailbox channel 0, maps the shared frequency SRAM window, offsets to `HI3660_STUB_CLOCK_DATA`, registers each stub clock, and publishes an OF provider.
- `recalc_rate()` reads the current frequency in MHz from shared memory and converts it to Hz.
- `set_rate()` constructs a two-word mailbox message, sends it asynchronously, marks TX done, and caches the requested rate locally.
- `hi3660_stub_clk_hw_get()` resolves clock IDs from DT phandle arguments.

## Dependencies
- Depends on mailbox APIs, OF clock-provider helpers, platform resources, MMIO mapping, and the Hi3660 DT clock ID bindings.

## Integration Points
- Intended to coexist with the full Hi3660 clock driver by covering firmware-controlled domains not directly modeled in the normal CRG tables.
- Exposes a standalone provider on the `"hisilicon,hi3660-stub-clk"` compatible.

## Risks
- `set_rate()` does not wait for firmware acknowledgment, so success means message submission, not guaranteed rate convergence.
- The provider trusts shared SRAM contents for `recalc_rate()`, which couples correctness to firmware behavior.
- Probe never explicitly releases the mailbox channel in this file; it relies on device-managed or subsystem cleanup behavior around driver lifetime.

## Test/Build Signals
- Build validation depends on `MAILBOX` and `STUB_CLK_HI3660`.
- Runtime signals include successful mailbox-channel allocation, readable shared SRAM frequency data, and correct DT phandle lookups for the four stub clocks.
