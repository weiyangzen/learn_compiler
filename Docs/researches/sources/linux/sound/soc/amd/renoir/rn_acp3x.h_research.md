# Research: sources/linux/sound/soc/amd/renoir/rn_acp3x.h

## Purpose

`rn_acp3x.h` is the shared Renoir ACP3x PDM header. It defines ACP address ranges, power/reset constants, PDM interrupt and WOV configuration values, PCM buffer limits, stream/device structures, MMIO helpers, and the machine-configuration probe hook.

## Important APIs/Data Structures

- Constants define ACP device count, physical base, register range, PCI device ID, power states, reset done mask, interrupt masks, PDM enable/status values, decimation, gain field, delays, and capture buffer limits.
- `struct pdm_dev_data` stores PDM IRQ, ACP base, and active capture substream.
- `struct pdm_stream_instance` stores DMA page count, channels, DMA address, byte baseline, and ACP base.
- `union acp_pdm_dma_count` exposes a 64-bit counter through high/low fields.
- `rn_readl()` and `rn_writel()` adapt absolute register offsets to mapped MMIO.
- `snd_amd_acp_find_config()` is declared for the PCI parent.

## Control Flow

The header has no independent execution. Renoir source files include it to share register constants and stream-state layouts. The inline MMIO helpers perform address normalization, and the PDM driver uses the counter union for PCM pointer reporting.

## Dependencies

It includes `rn_chip_offset_byte.h` for Renoir register offsets. It references PCI and PCM types used by the listed Renoir source files.

## Integration Points

`rn-pci-acp3x.c` uses the PCI/power/resource constants and config hook. `acp3x-pdm-dma.c` uses PDM constants, structures, MMIO helpers, and buffer limits. `acp3x-rn.c` includes it for shared platform context.

## Risks

Like the Raven header, the MMIO helpers expect absolute register constants and subtract `ACP_PHY_BASE_ADDRESS`; incorrect address formation breaks all register access. Fixed capture constraints and PDM memory window constants are embedded here, so hardware variants need header updates. The declared config function is external to this subset and must be supplied by the wider build.

## Test/Build Signals

Build signals are successful inclusion by all Renoir files and resolution of ACP/PDM constants. Runtime signals include correct ACP MMIO access, PDM interrupt bit handling, valid WOV byte-counter reads, and successful use of `snd_amd_acp_find_config()` by the PCI parent.
