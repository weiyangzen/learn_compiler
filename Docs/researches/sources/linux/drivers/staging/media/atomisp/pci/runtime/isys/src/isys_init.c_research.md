# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_init.c

## Purpose
This file initializes and uninitializes the input system for ISP2400 and ISP2401 variants.

## Important APIs/data structures
Public APIs are `ia_css_isys_init()` and `ia_css_isys_uninit()`. Internal helpers are `ia_css_isys_2400_init()` and `ia_css_isys_2401_init()`. ISP2400 setup uses `backend_channel_cfg_t` and target config structures; ISP2401 setup initializes resource managers and IRQ status.

## Control flow
`ia_css_isys_init()` dispatches on `IS_ISP2401`. The 2400 path resets input-system configuration, configures CSI xmem channels for ports A/B/C, and commits configuration. The 2401 path initializes CSI RX LUT, ibuf, DMA, and stream2mmio managers, sets DMA max burst size to non-burst, and enables ISYS IRQ status units. Uninit tears down only the ISP2401 managers.

## Dependencies
It depends on `input_system.h`, ISYS public APIs, platform support, `isys_dma_public.h`, and `isys_irq.h`.

## Integration points
This is the top-level lifecycle hook for all ISYS runtime code. It prepares resource managers used by `virtual_isys.c` and hardware configuration used by RX paths.

## Risks
Partial failure in the ISP2400 path returns immediately without rollback of earlier channel configuration. ISP2401 init assumes manager initialization cannot fail. Uninit does not touch ISP2400 configuration.

## Test/build signals
Tests should cover both dispatch paths, ISP2400 channel configuration error propagation, ISP2401 manager reset, DMA burst setting, IRQ status enable calls, and uninit state cleanup.
