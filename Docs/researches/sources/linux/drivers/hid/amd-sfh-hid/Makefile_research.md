# Research: sources/linux/drivers/hid/amd-sfh-hid/Makefile

## Purpose
This Makefile builds the AMD SFH HID driver as the `amd_sfh.o` aggregate when `CONFIG_AMD_SFH_HID` is selected.

## Important APIs/Data Structures
- `obj-$(CONFIG_AMD_SFH_HID) += amd_sfh.o` defines the module/built-in target.
- `amd_sfh-objs` includes `amd_sfh_hid.o`, `amd_sfh_client.o`, `amd_sfh_pcie.o`, descriptor code, and SFH 1.1 support objects.
- `ccflags-y += -I $(src)/` adds the driver directory to the include search path for nested includes.

## Control Flow
There is no runtime flow. Kbuild composes the aggregate object from the listed implementation files and descends into nested source paths as normal object inputs.

## Dependencies
The build is driven entirely by `CONFIG_AMD_SFH_HID`. It assumes all listed C files are present and that relative includes under `hid_descriptor/` and `sfh1_1/` resolve with the added include path.

## Integration Points
This file ties together PCI discovery, HID low-level transport, client lifecycle, report descriptor generation, and SFH 1.1 support into one kernel module.

## Risks
Missing any object can leave required ops unset. Descriptor and SFH 1.1 code are linked into the same aggregate, so compile errors in optional-looking SFH 1.1 code still break the whole AMD SFH driver build.

## Test/Build Signals
`make drivers/hid/amd-sfh-hid/` or a kernel/module build with `CONFIG_AMD_SFH_HID=m` should compile all aggregate members and produce the `amd-sfh` module.
