# Research: sources/linux/sound/soc/sof/intel/Kconfig

## Purpose
This Kconfig file defines the selectable and helper configuration symbols for Intel Sound Open Firmware support. It separates the Intel SOF toplevel prompt from ACPI-only Atom/Broadwell platforms and PCI HDA/cAVS/ACE platforms, and wires each public platform option to the common SOF, IPC, HDA, SoundWire, and bus-driver support it needs.

## Important APIs/Data Structures
The key "data" in this file is the dependency graph expressed through `config`, `depends on`, `select`, and `default`. `SND_SOC_SOF_INTEL_TOPLEVEL` is the user-visible Intel gate. `SND_SOC_SOF_INTEL_COMMON`, `SND_SOC_SOF_INTEL_ATOM_HIFI_EP`, `SND_SOC_SOF_INTEL_HIFI_EP_IPC`, `SND_SOC_SOF_INTEL_APL`, `SND_SOC_SOF_INTEL_CNL`, `SND_SOC_SOF_INTEL_ICL`, and `SND_SOC_SOF_INTEL_TGL` are helper symbols selected by actual platform options.

## Control Flow
Configuration flow starts with `SND_SOC_SOF_INTEL_TOPLEVEL`. If ACPI SOF support is enabled, Baytrail/Braswell/Cherrytrail select the Atom HiFi endpoint path and Broadwell selects the HiFi endpoint IPC path. If PCI SOF support is enabled, Merrifield selects the Atom endpoint, Skylake/Kabylake select the SKL helper, ApolloLake/GeminiLake select the APL helper, CannonLake/CoffeeLake/CometLake select the CNL helper, and newer generations layer on CNL-style HDA plus SoundWire and IPC3/IPC4 support.

## Dependencies
The file depends on global SOF symbols such as `SND_SOC_SOF_ACPI`, `SND_SOC_SOF_PCI`, `SND_SOC_SOF_IPC3`, `SND_SOC_SOF_IPC4`, `SND_SOC_SOF_ACPI_DEV`, and `SND_SOC_SOF_PCI_DEV`. It also pulls in Intel match/config layers through `SND_SOC_ACPI_INTEL_MATCH`, `SND_SOC_INTEL_MACH`, `SND_INTEL_DSP_CONFIG`, and optionally `IOSF_MBI` for Baytrail-class systems.

## Integration Points
These symbols are consumed by the Intel SOF Makefile to decide which object modules are built. The helper symbols also decide which runtime operation families are available: Atom HiFi endpoint objects, HDA generic/common objects, IPC3, IPC4, and SoundWire baseline support.

## Risks
Incorrect `select` relationships can silently build incomplete platform drivers, especially where a visible platform option relies on a hidden helper such as `SND_SOC_SOF_INTEL_CNL`. Broad platform helpers that select both IPC3 and IPC4 can increase build surface and namespace coupling. Defaults tied to `SND_SOC_SOF_ACPI` or `SND_SOC_SOF_PCI` also affect distribution kernels by enabling more drivers automatically.

## Test/Build Signals
Build coverage is visible by enabling representative symbols: `SND_SOC_SOF_BAYTRAIL`, `SND_SOC_SOF_BROADWELL`, `SND_SOC_SOF_APOLLOLAKE`, and `SND_SOC_SOF_CANNONLAKE`. Expected build output should include the matching objects named in the Makefile and should not produce missing-symbol errors for selected IPC, HDA, ACPI, PCI, or SoundWire helpers.
