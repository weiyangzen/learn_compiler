# Research: sources/linux/drivers/platform/x86/intel/pmt/class.h

## Purpose
`class.h` is the private/shared PMT class interface. It defines PMT access decoding macros, PMT entry and namespace structures, telemetry endpoint structure, and exported helper prototypes used by PMT feature drivers.

## Important APIs/Data Structures
- `ACCESS_BARID` and `ACCESS_LOCAL` define supported PMT discovery access types.
- `GET_BIR()` and `GET_ADDRESS()` decode PMT base-offset register fields.
- `struct telem_endpoint` describes a registered telemetry endpoint with device, header, callbacks, base, presence flag, and reference count.
- `struct intel_pmt_header` stores decoded discovery header fields.
- `struct intel_pmt_entry` stores all state for one PMT class device, including MMIO bases, sysfs binary attribute, optional feature attributes, GUID, size, feature flags, RMID count, and xarray device ID.
- `struct intel_pmt_namespace` lets feature drivers provide a name, ID allocator, header decoder, and optional endpoint registration callback.

## Control Flow
This header does not execute code, but it defines the feature-driver contract: a driver decodes a PMT discovery header into `intel_pmt_entry.header`, then `class.c` populates and registers the entry under a namespace. Optional feature discovery is compiled in through `intel_pmt_get_features()` when discovery support is enabled.

## Dependencies
The header depends on Intel VSEC declarations, xarray, MMIO, error helpers, bit macros, and PMT telemetry definitions from `telemetry.h`.

## Integration Points
`class.c` implements the declared helpers. `crashlog.c` embeds `struct intel_pmt_entry` as the first member of `struct crashlog_entry`, then uses `intel_pmt_dev_create()` and `intel_pmt_dev_destroy()`. Telemetry and discovery drivers use the same namespace mechanism.

## Risks
`struct intel_pmt_entry` is shared across feature drivers, so layout and lifetime assumptions matter. `struct telem_endpoint` is referenced by PMC code through a forward declaration, making namespace and lifetime management important. Access-type macros assume the lower three bits are BAR index and the remaining bits are address.

## Test/Build Signals
Compile coverage comes from all PMT feature drivers. Linkage signals include namespace exports from `class.c`. Runtime validation is indirect through successful PMT class device creation and telemetry endpoint registration.
