# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hdcp_regs.h

## Purpose

`intel_hdcp_regs.h` defines the i915 display MMIO register addresses and bit fields used by HDCP 1.4 and HDCP 2.2 authentication, encryption, repeater processing, key loading, and stream status. It abstracts the platform split between port-based registers on older hardware and transcoder-based registers on display version 12 and newer.

## Important APIs and Data Structures

- `TRANS_HDCP(__i915)` selects transcoder-based HDCP register addressing for display version 12 and newer.
- Key registers: `HDCP_KEY_CONF`, `HDCP_KEY_STATUS`, `HDCP_AKSV_LO`, and `HDCP_AKSV_HI`, with bits for key load, key clear, fuse progress/error/done, and Aksv send.
- Repeater/SHA registers: `HDCP_REP_CTL`, `HDCP_SHA_V_PRIME_H*`, `HDCP_SHA_V_PRIME(h)`, and `HDCP_SHA_TEXT`, with bits for repeater presence, SHA text width, readiness, completion, and V match.
- HDCP 1.4 authentication registers: `HDCP_CONF()`, `HDCP_ANINIT()`, `HDCP_ANLO()`, `HDCP_ANHI()`, `HDCP_BKSVLO()`, `HDCP_BKSVHI()`, `HDCP_RPRIME()`, and `HDCP_STATUS()`.
- HDCP 2.2 registers: `HDCP2_AUTH()`, `HDCP2_CTL()`, `HDCP2_STATUS()`, `HDCP2_STREAM_STATUS()`, and `HDCP2_AUTH_STREAM()`.
- Status bits include `HDCP_STATUS_ENC`, `HDCP_STATUS_RI_MATCH`, `HDCP_STATUS_AN_READY`, `LINK_AUTH_STATUS`, `LINK_ENCRYPTION_STATUS`, and `STREAM_ENCRYPTION_STATUS`.

## Control Flow

This header has no runtime control flow, but the macros encode the register-selection flow used by `intel_hdcp.c` and `intel_hdmi.c`. When common code passes a display, transcoder, and port into `HDCP_*()` or `HDCP2_*()` macros, the macro chooses transcoder registers on display version 12 or newer and port/pipe registers on older hardware. HDCP 1.4 flow uses the key, An, BKSV, Ri, status, and SHA macros. HDCP 2.2 flow uses auth/control/status and stream-status macros to request and verify link encryption.

## Dependencies

The header depends on `intel_display_reg_defs.h` for `_MMIO`, `_MMIO_TRANS`, `_MMIO_PORT`, `_PICK`, `REG_BIT`, and `REG_GENMASK`. It also depends on platform/display version macros being available to macro callers.

## Integration Points

The main integration point is `intel_hdcp.c`, which uses nearly all of these register definitions for shared HDCP state-machine operations. `intel_hdmi.c` uses `HDCP_RPRIME()`, `HDCP_STATUS()`, and signalling-related HDCP register status during HDMI link checks. Other protocol files can use the same register definitions through the common HDCP shim pattern.

## Risks

Register macro correctness is critical. A wrong port/transcoder mapping can program HDCP state on the wrong output, which is especially risky across display version 12 transitions and MST use. Some fields overlap by generation, so callers must pass the correct `cpu_transcoder` and `port`. Repeater SHA control bits include generation-specific DDI/transcoder mappings, and the `HDCP_DDIE_SHA1_M0` comment notes a possible bspec discrepancy, so changes here require hardware-spec validation.

## Test and Build Signals

Build signals include macro expansion errors, invalid register definitions, or missing bitfield macros. Runtime signals include correct HDCP key loading, An capture, Ri match, encryption status changes, SHA V prime validation, and HDCP 2.2 link/stream encryption status across pre-display-12 and display-12-plus platforms.
