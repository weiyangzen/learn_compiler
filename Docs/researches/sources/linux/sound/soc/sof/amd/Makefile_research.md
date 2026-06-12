# Research: sources/linux/sound/soc/sof/amd/Makefile

## Purpose
Declares AMD SOF module composition for the common ACP transport and per-platform PCI/DAI modules.

## Important APIs/Data Structures
`snd-sof-amd-acp-y` combines `acp.o`, loader, IPC, PCM, stream, trace, and common ops. Per-platform aggregates combine one PCI entry file with one platform DAI/ops file, such as `pci-rn.o renoir.o`.

## Control Flow
The common module is built when `CONFIG_SND_SOC_SOF_AMD_COMMON` is enabled. Optional `acp-probes.o` is appended when ACP probe support is configured. Platform modules are emitted by their matching Kconfig symbols.

## Dependencies
Consumes AMD SOF Kconfig symbols and relies on common exported namespace symbols from `snd-sof-amd-acp`.

## Integration Points
Per-platform modules import `SND_SOC_SOF_AMD_COMMON` and `SND_SOC_SOF_PCI_DEV`, then call into SOF PCI probing with platform descriptors.

## Risks
The split module model requires namespace imports and matching Kconfig selections; missing the common module breaks per-platform linkage.

## Test/Build Signals
Build logs should show one common ACP object aggregate and platform modules only for enabled AMD variants.
