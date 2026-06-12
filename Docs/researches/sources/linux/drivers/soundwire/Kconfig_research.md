# Research: sources/linux/drivers/soundwire/Kconfig

## Purpose
This file defines the Kconfig surface for the SoundWire subsystem and the platform-specific SoundWire manager/master drivers built under `drivers/soundwire`.

## Important APIs and Data Structures
- `menuconfig SOUNDWIRE` is the top-level tristate gate for SoundWire support.
- `config SOUNDWIRE_AMD` enables the AMD SoundWire Manager driver.
- `config SOUNDWIRE_CADENCE` is an internal tristate selected by platform drivers that use Cadence IP.
- `config SOUNDWIRE_INTEL` enables the Intel SoundWire Master driver.
- `config SOUNDWIRE_QCOM` enables the Qualcomm SoundWire Master driver.
- `config SOUNDWIRE_GENERIC_ALLOCATION` enables the generic bandwidth-allocation helper module.

## Control Flow
The top-level `SOUNDWIRE` option is available only when ACPI or OF firmware description is available and when `SND_SOC_SDCA_OPTIONAL` is satisfied. When enabled, the subordinate driver choices become visible or selectable. AMD and Intel select `SOUNDWIRE_GENERIC_ALLOCATION`; Intel also selects `SOUNDWIRE_CADENCE` and `AUXILIARY_BUS`; Cadence itself selects `CRC8`.

## Dependencies
SoundWire requires firmware description through ACPI or OF. AMD and Intel both depend on ACPI and ASoC. Qualcomm depends on ASoC and implies SLIMbus. Intel carries additional dependency expressions for SOF HDA multi-link and HDA MMIO compatibility.

## Integration Points
This file controls which objects in the local Makefile are built. It also shapes cross-driver integration: AMD and Intel rely on the generic allocation module, Intel relies on the Cadence helper, and Qualcomm may integrate with SLIMbus.

## Risks
- Dependency expressions such as `SND_SOC_SOF_HDA_MLINK || !SND_SOC_SOF_HDA_MLINK` are compatibility constraints that can be easy to misread as no-ops; their purpose is to keep dependency resolution legal across configurations.
- `SOUNDWIRE_CADENCE` has no prompt, so it is expected to be selected by another driver rather than manually enabled.
- Missing `SOUNDWIRE_GENERIC_ALLOCATION` selection in a new manager driver would leave `bus->compute_params` unset unless the driver provides its own callback.

## Test and Build Signals
- `make menuconfig` or `scripts/config` should show `SOUNDWIRE` only when ACPI or OF support exists.
- Build matrix coverage should include `SOUNDWIRE=m`, AMD, Intel, Qualcomm, and debugfs/IRQ-domain combinations.
- Link errors around `sdw_compute_params` or Cadence symbols would indicate incorrect Kconfig selection.
