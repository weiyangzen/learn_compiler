# Research: sources/linux/arch/powerpc/platforms/512x/mpc512x_lpbfifo.c

## Purpose
This file is the LocalPlus Bus FIFO driver for MPC512x. It coordinates LPB FIFO hardware with a DMA engine channel so memory-to-device and device-to-memory transfers can be submitted through a shared FIFO service API.

## Important APIs/Data Structures
`struct lpbfifo_data` is the singleton device state. `struct cs_range` caches LocalBus chip-select windows. The exported API is `mpc512x_lpbfifo_submit()`, which accepts `struct mpc512x_lpbfifo_request`. Probe/remove are wired through a `platform_driver`.

## Control Flow
Probe requests the DMA channel, maps FIFO registers, loads LocalBus ranges, maps the IRQ, resets hardware, and installs `mpc512x_lpbfifo_irq()`. Submission takes the lock, rejects concurrent transfers, stores the active request, and calls `mpc512x_lpbfifo_kick()`. Kick validates alignment and chip-select coverage, configures DMA, programs FIFO control/status behavior, starts the FIFO, and submits DMA. Completion requires both the hardware IRQ and DMA callback for write transfers; read transfers complete in the DMA callback only.

## Dependencies
Depends on OF resources, the DMA engine API, LocalBus `ranges` parsing, big-endian MMIO helpers, and platform-driver infrastructure.

## Integration Points
Exports `mpc512x_lpbfifo_submit()` for other kernel code that needs DMA-assisted LPB transactions. DT integration is through the `fsl,mpc512x-lpbfifo` compatible node plus the shared `fsl,mpc5121-localbus` range map.

## Risks
Global singleton state means only one FIFO instance and one in-flight request are supported. Alignment, burst, and chip-select assumptions are strict; malformed requests fail or can trigger hardware resets. Remove forcibly terminates DMA and invalidates the shared register pointer.

## Test/Build Signals
Build signals include successful export of `mpc512x_lpbfifo_submit()` and driver registration. Runtime signals are the probe success log, explicit error paths for bad DT or DMA setup, and callback delivery only after both DMA and LPBFIFO completion conditions are met.
