# Research: sources/linux/sound/soc/sof/Kconfig

## Purpose
Defines the SOF top-level configuration menu, enumeration bus options, client/debug features, nocodec/developer options, and IPC version selectors.

## Important APIs/Data Structures
Key symbols include `SND_SOC_SOF_TOPLEVEL`, `SND_SOC_SOF`, bus wrappers `SND_SOC_SOF_PCI`, `SND_SOC_SOF_ACPI`, `SND_SOC_SOF_OF`, client/probe options, and `SND_SOC_SOF_IPC3`/`SND_SOC_SOF_IPC4`.

## Control Flow
The menu gates all SOF platform submenus. User-visible bus and developer/debug options select hidden implementation symbols. Platform Kconfig files are sourced at the end for AMD, i.MX, Intel, Mediatek, and Xtensa.

## Dependencies
Depends on kernel config capabilities such as PCI, ACPI, OF, EXPERT, and ASoC topology/compress support.

## Integration Points
The selected symbols drive `sound/soc/sof/Makefile` object inclusion and platform-specific Kconfig selections.

## Risks
Hidden `select` relationships can enable SOF core features without expressing full runtime dependencies. Nocodec and debug options are explicitly development oriented and can change machine-driver behavior.

## Test/Build Signals
Build configuration should show `SND_SOC_SOF` plus exactly the required bus, platform, and IPC options. Invalid combinations generally surface as missing objects or unmet dependency diagnostics.
