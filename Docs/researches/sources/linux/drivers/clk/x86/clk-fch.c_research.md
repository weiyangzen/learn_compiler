# Research: sources/linux/drivers/clk/x86/clk-fch.c

## Purpose
This file registers AMD FCH output clocks, modeling either a simple gated 48 MHz output or a 48/25 MHz muxed output depending on the detected CPU PCI ID.

## Important APIs/Data Structures
- `hws[]` holds the small set of registered clock hardware objects.
- `fch_pci_ids[]` identifies the CPU model that supports the 25 MHz muxed clock path.
- `fch_clk_probe()` builds fixed-rate parents, optional mux, gate clock, and a clkdev mapping under the platform-provided name.
- `fch_clk_remove()` unregisters the created hardware clocks.

## Control Flow
- Probe reads platform data for MMIO base and target clock name, then locates PCI device `0:0.0` to determine the supported clock topology.
- On supported CPUs it registers `clk48MHz`, `clk25MHz`, `oscout1_mux`, and gated `oscout1`, setting the mux default to 48 MHz.
- On other CPUs it only registers `clk48MHz` and a gate rooted directly on that parent.

## Dependencies
- Depends on platform data `struct fch_clk_data`, PCI enumeration, common clock framework helpers, and the AMD platform-device stack.

## Integration Points
- Exposes the resulting `oscout1` through a clkdev lookup using the name supplied in platform data.

## Risks
- Global `hws[]` storage means this driver assumes a single effective instance.
- The remove path appears to invert the count logic: on matching CPUs it unregisters only `CLK_MAX_FIXED` entries, while on non-matching CPUs it uses `ST_MAX_CLKS`, which looks inconsistent with probe allocation and may leave clocks registered or attempt to unregister uninitialized slots.

## Test/Build Signals
- Build success requires `CONFIG_X86_AMD_PLATFORM_DEVICE`.
- Runtime signals are successful probe, correct mux presence on supported CPUs, and clean unregister on remove.
