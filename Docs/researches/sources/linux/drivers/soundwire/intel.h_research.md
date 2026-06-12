# Research: sources/linux/drivers/soundwire/intel.h

## Purpose
`intel.h` is the private Intel SoundWire link header shared by the Intel link, init, common bus, and hardware-generation files. It defines the per-link resource contract, Intel runtime container, firmware property storage, register access helpers, and callback wrappers that isolate generic link code from generation-specific hardware operations.

## Important APIs and Data Structures
- `struct sdw_intel_link_res` carries platform-provided MMIO bases, SHIM/ALH pointers, IRQ, parent ops, locks, masks, Cadence pointer, HDaudio bus pointer, clock-stop quirks, and hardware ops.
- `struct sdw_intel` embeds `struct sdw_cdns`, identifies the link instance, points to `sdw_intel_link_res`, tracks startup, and stores BPT/debugfs state.
- `struct sdw_intel_bpt` tracks ACE2.x bulk protocol transport DMA streams and buffer sizes.
- `struct sdw_intel_prop` stores Intel-specific firmware properties used by ACE2.x vendor SHIM programming.
- `enum intel_pdi_type` classifies input, output, and bidirectional PDIs for DAI creation.
- Inline wrappers such as `sdw_intel_start_bus()`, `sdw_intel_link_power_up()`, `sdw_intel_sync_go()`, and `sdw_intel_register_dai()` guard access to optional callbacks in `struct sdw_intel_hw_ops`.

## Control Flow
The header's wrappers are used by common code when a link starts, stops, resumes, or performs a bank switch. Each wrapper checks that `sdw`, `link_res`, `hw_ops`, and the requested callback exist before dispatching. When a callback is absent, most wrappers return `-ENOTSUPP`; pure notifications return without action; sync-check returns `false`; link-count defaults to four for older generations.

The inline register helpers centralize `readl`, `writel`, `readw`, and `writew` use on base-plus-offset addresses. `cdns_to_intel()` converts the embedded Cadence object back to the Intel runtime container for callbacks entered from Cadence or common SoundWire code.

## Dependencies
This header depends on SoundWire core types, Cadence master types included by users, HDaudio bus forward declarations, and Intel hardware operation declarations from public SoundWire Intel headers. It does not implement policy itself but defines the ABI between `intel_auxdevice.c`, `intel_bus_common.c`, `intel.c`, and `intel_ace2x.c`.

## Integration Points
- `intel_init.c` populates `sdw_intel_link_res` before auxiliary devices probe.
- `intel_auxdevice.c` stores `sdw_intel_link_res` in the link device and calls wrapper APIs during PM and startup.
- `intel.c` and `intel_ace2x.c` provide concrete `sdw_intel_hw_ops`.
- `intel_ace2x_debugfs.c` uses the `struct sdw_intel` debugfs slot and register helpers.

## Risks
- Wrapper fallback values are part of behavior. Returning `-ENOTSUPP` for a missing required callback can surface late during startup instead of at probe.
- The default link count of four is only valid for older generations; newer-generation code must provide `get_link_count`.
- `sdw_intel_link_res` mixes shared controller state and per-link state, so callers must respect lock ownership for SHIM and HDaudio EML access.
- Raw MMIO helper functions do not validate offsets.

## Test and Build Signals
Compile-time signal is successful inclusion from all Intel SoundWire implementation files without circular type dependencies. Runtime signal is that a populated `sdw_intel_link_res` dispatches to the correct generation ops. Tests should check missing optional callback behavior, older-generation default link-count behavior, and multi-link shared-mask accesses through generation ops.
