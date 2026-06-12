# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dprtc.h

## Purpose
This header publishes the DPAA2 Data Path Real Time Counter API used by driver code that needs to control a DPRTC object through the Management Complex. It abstracts command payload details behind function prototypes and provides IRQ/event constants.

## Important APIs/data structures
The API consists of `dprtc_open()`, `dprtc_close()`, `dprtc_set_irq_enable()`, `dprtc_get_irq_enable()`, `dprtc_set_irq_mask()`, `dprtc_get_irq_mask()`, `dprtc_get_irq_status()`, and `dprtc_clear_irq_status()`. The file forward-declares `struct fsl_mc_io` so callers do not need command internals from `<linux/fsl/mc.h>` through this header.

Important constants are `DPRTC_MAX_IRQ_NUM`, `DPRTC_IRQ_INDEX`, `DPRTC_EVENT_PPS`, `DPRTC_EVENT_ETS1`, and `DPRTC_EVENT_ETS2`. The event constants are mask bits passed through the IRQ mask/status functions.

## Control flow
The intended use is session-oriented. A caller opens a DPRTC object by ID, receives a token, configures IRQ masks and enables, polls or handles status bits, clears handled status bits, then closes the token. The header itself contains declarations only.

## Dependencies
This file depends on Linux integer typedefs such as `u8`, `u16`, `u32`, and the external Management Complex I/O object. The implementation dependency is `dprtc.c`, which maps these prototypes to packed command messages defined in `dprtc-cmd.h`.

## Integration points
The header is the stable include boundary for other DPAA2 or time-counter-aware components. It keeps object users independent from the binary command layouts. The event masks integrate with DPRTC hardware events for PPS and external timestamp sources.

## Risks
The API exposes raw command flags, IRQ indices, masks, and status values without type-safe wrappers. Misusing a token from another object, passing an unsupported IRQ index, or clearing the wrong status bit will be detected only by firmware or by lost events. Event mask values must remain synchronized with MC firmware definitions.

## Test/build signals
Build coverage comes from any translation unit including this header and linking against `dprtc.c`. Runtime validation should check that open returns a token, that mask/readback operations preserve expected bits, and that clearing status removes pending DPRTC event bits.
