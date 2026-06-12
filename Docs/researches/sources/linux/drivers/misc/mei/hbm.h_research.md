# Research: sources/linux/drivers/misc/mei/hbm.h

## Purpose
`hbm.h` is the public internal header for the MEI Host Bus Message layer. It exposes the HBM state enum and the protocol functions used by startup, interrupt handling, client operations, DMA setup, notification, and power management code.

## Important APIs/Data Structures
The central data structure is `enum mei_hbm_state`, covering `MEI_HBM_IDLE`, `MEI_HBM_STARTING`, `MEI_HBM_CAP_SETUP`, `MEI_HBM_DR_SETUP`, `MEI_HBM_ENUM_CLIENTS`, `MEI_HBM_CLIENT_PROPERTIES`, `MEI_HBM_STARTED`, and `MEI_HBM_STOPPED`. Declared APIs include state stringification (`mei_hbm_state_str()`), dispatch (`mei_hbm_dispatch()`), lifecycle reset/idle/start (`mei_hbm_idle()`, `mei_hbm_reset()`, `mei_hbm_start_req()`, `mei_hbm_start_wait()`), client control requests, version support checking, power-gating commands, notifications, and client DMA map/unmap requests.

## Control Flow
The header defines the call surface but no executable flow. Typical flow is: `init.c` calls start functions, hardware interrupt threads route HBM packets to `mei_hbm_dispatch()`, and client operation code calls the connect/disconnect/flow-control/notify/DMA functions when queued work reaches the write path.

## Dependencies
It forward-declares `struct mei_device`, `struct mei_msg_hdr`, `struct mei_cl`, and `struct mei_dma_data` to avoid including full definitions. The actual wire structures and command constants come from `hw.h`, while implementation details live in `hbm.c`.

## Integration Points
`interrupt.c`, `init.c`, `hw-me.c`, `client` helpers, and runtime PM paths include or rely on these declarations. The enum values are stored in `struct mei_device::hbm_state` and are surfaced through state checks and debug output.

## Risks
The state enum must stay synchronized with `mei_hbm_state_str()` and all state comparisons in `hbm.c`. Adding a new HBM phase without updating timer handling, state validation, or wait conditions can create startup hangs or unexpected resets.

## Test/Build Signals
Compilation will catch signature mismatches between callers and `hbm.c`. Runtime validation is indirect: MEI startup reaches `MEI_HBM_STARTED`, `hbm_ver` sysfs reports a negotiated version, and client ioctls can complete after enumeration.
