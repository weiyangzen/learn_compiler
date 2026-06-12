# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_hrt.c

## Purpose
`sh_css_hrt.c` provides low-level HRT hardware-status helpers for checking CSS system idleness and waiting for the SP to become idle or signal completion.

## Important APIs/Data Structures
The implemented APIs are `sh_css_hrt_system_is_idle()` and `sh_css_hrt_sp_wait()`. It uses `fifo_channel_t` and `fifo_channel_state_t` to scan FIFO monitor channels, plus SP/ISP control register bit accessors and IRQ register accessors.

## Control Flow
`sh_css_hrt_system_is_idle()` checks the SP idle bit, the ISP idle bit, and every FIFO monitor channel. Any non-idle condition emits a warning and causes the function to return `false`. `sh_css_hrt_sp_wait()` busy-waits with `udelay(1)` until the SP idle bit is set or a software interrupt bit appears in the IRQ status register.

## Dependencies
The file includes inline-enabled HRT interfaces for event FIFO, SP, ISP, IRQ, and FIFO monitor access. It also depends on `device_access.h`, `platform_support.h`, `ia_css_debug.h`, and `sh_css_internal.h` constants.

## Integration Points
These helpers are used by CSS teardown, synchronization, and parameter/shading flows that need to avoid touching hardware while SP/ISP work is in flight. They sit directly above hardware register access and below higher-level stream/pipe management.

## Risks
`sh_css_hrt_sp_wait()` has no timeout, so a stuck SP without the expected interrupt can spin forever. Idleness checking is diagnostic-only and does not attempt recovery. Register semantics must match the current hardware generation.

## Test/Build Signals
Build signals require all inline HRT accessors and register constants to be available. Runtime validation should cover normal SP completion, SW interrupt completion, and diagnostics for nonempty FIFO channels. No standalone tests are present.
