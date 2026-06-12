# Research: sources/linux/drivers/nvmem/s32g-ocotp-nvmem.c

## Purpose
Exposes NXP S32G OCOTP fuses as a read-only NVMEM provider with explicit keepout ranges.

## Important APIs/data structures
`struct s32g_ocotp_priv` stores device and MMIO base. `s32g_ocotp_read()` copies 32-bit words with `ioread32()`. `s32g_keepouts` masks reserved or inaccessible address ranges.

## Control flow
Probe maps the resource, stores device/private data, sets config size from resource, and registers NVMEM. Reads loop over full 32-bit words until requested bytes are consumed.

## Dependencies
Uses platform resource mapping, OF match data, NVMEM keepout support, and MMIO accessors.

## Integration points
Matches `nxp,s32g2-ocotp`; legacy fixed cells are supported outside keepouts.

## Risks
The read callback ignores trailing non-word bytes. Keepout correctness is central to preventing consumers from touching reserved ranges. Static config mutation limits multi-instance safety.

## Test/build signals
Probe failure `Cannot map OCOTP device` identifies resource mapping issues; NVMEM registration result is returned directly.
