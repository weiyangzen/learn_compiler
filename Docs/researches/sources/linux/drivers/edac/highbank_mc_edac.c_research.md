# Research: sources/linux/drivers/edac/highbank_mc_edac.c

## Purpose
This driver provides EDAC memory-controller support for Calxeda Highbank and ECX-2000 DDR controllers. It maps controller error and interrupt registers, reports CE/UE events with page/offset data, and exposes a simple injection attribute for testing ECC handling.

## Important APIs/Data Structures
- `struct hb_mc_drvdata`: private MMIO bases for error and interrupt register blocks.
- `struct hb_mc_settings`: per-compatible offsets for error and interrupt windows.
- Runtime handlers: `highbank_mc_err_handler()`, `highbank_mc_err_inject()`, `highbank_mc_inject_ctrl()`.
- Probe/remove: `highbank_mc_probe()` and `highbank_mc_remove()`.
- Sysfs attribute group `highbank_dev_groups` containing writable `inject_ctrl`.

## Control Flow
Probe matches the device-tree compatible string to select offset layout, allocates a two-layer EDAC MC object, maps the controller register range, computes error and interrupt block bases, checks whether ECC is present/enabled from the `HB_DDR_ECC_OPT` mode bits, fills a single synthetic DIMM description, registers the EDAC MC with the injection group, and requests one IRQ. At runtime, the interrupt handler reads interrupt status, reports UE using the uncorrectable address register and CE using the correctable address plus extracted syndrome, then acknowledges all asserted status bits. The writable `inject_ctrl` attribute accepts a hex syndrome and programs fault-write-control bits to trigger an injected error.

## Dependencies
- Platform-device, OF matching, MMIO, interrupt APIs, and EDAC MC core.
- Internal EDAC module declarations from `edac_module.h`.

## Integration Points
- Integrates with the standard EDAC MC layer through `edac_mc_add_mc_with_groups()`.
- Binds to either `calxeda,hb-ddr-ctrl` or `calxeda,ecx-2000-ddr-ctrl`.
- Uses a single-DIMM model because the hardware abstraction exported here is coarse.

## Risks
- The DIMM topology is synthetic and fixed, so userspace sees less detail than the physical memory configuration may have.
- ECC capability detection is based on a small field in one control register; bad firmware setup could disable the driver entirely.
- Injection writes directly to hardware control bits, so misuse can intentionally create memory errors.

## Test/Build Signals
- The writable `inject_ctrl` sysfs attribute is the main built-in test hook.
- Runtime validation includes IRQ delivery, correct syndrome extraction, and proper interrupt acknowledgment.
- No standalone tests exist beyond hardware-driven or injected EDAC events.
