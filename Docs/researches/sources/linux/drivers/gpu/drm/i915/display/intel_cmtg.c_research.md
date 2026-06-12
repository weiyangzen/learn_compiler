# Research: sources/linux/drivers/gpu/drm/i915/display/intel_cmtg.c

## Purpose
`intel_cmtg.c` handles Common Primary Timing Generator sanitization. The driver does not actively use CMTG, but it reads inherited firmware state and disables CMTG when the platform allows doing so safely without a modeset.

## Important APIs and Data Structures
- `struct intel_cmtg_config` records whether CMTG A/B are enabled and whether transcoders A/B are secondary to CMTG.
- `intel_cmtg_has_cmtg_b()` gates second-CMTG support to display version 20 and newer.
- `intel_cmtg_has_clock_sel()` gates clock-select cleanup to display version 14 and newer.
- The single public API is `intel_cmtg_sanitize(struct intel_display *display)`.

## Control Flow
`intel_cmtg_sanitize()` exits if the platform lacks CMTG. Otherwise it reads `TRANS_CMTG_CTL_A`, optionally `TRANS_CMTG_CTL_B`, and per-transcoder secondary mode state via `TRANS_DDI_FUNC_CTL2()`, then logs the inherited configuration. If disabling would require a modeset on pre-display-version-20 platforms, it leaves the state alone. Otherwise `intel_cmtg_disable()` clears secondary mode on transcoders A/B, clears `CMTG_ENABLE` on enabled CMTGs, and updates `CMTG_CLK_SEL` fields to disabled where applicable.

## Dependencies
The file depends on CMTG register macros, CRTC/transcoder definitions, display device feature predicates, display power-domain access, `intel_de` register helpers, display register definitions for `TRANS_DDI_FUNC_CTL2()`, and DRM logging/string helpers.

## Integration Points
The function is intended for display sanitization before port PLLs are disabled, because inherited CMTG may depend on a port PLL clock. It interacts with transcoder power domains to read secondary mode only when enabled and with display-register programming to detach transcoders from CMTG.

## Risks
The driver currently lacks full CMTG state tracking, so cases that need a modeset are intentionally not disabled. If sanitization is called after relevant PLLs are powered down, register access or disable sequencing may be invalid. Platform guards matter: CMTG B exists only on newer hardware, and clock-select programming is available only from display version 14. Leaving inherited CMTG enabled on unsupported paths may affect later modesets, but disabling it incorrectly may break active firmware-initialized display timing.

## Test and Build Signals
Build coverage validates CMTG register macros, transcoder constants, and power-domain helpers. Runtime signals include the CMTG readout debug line and "Disabling CMTG A/B" messages. Useful validation cases are booting with firmware-enabled CMTG, display version 14-19 secondary-transcoder cases that must be left alone, display version 20+ cases with CMTG B, and sanitization ordering relative to PLL shutdown.
