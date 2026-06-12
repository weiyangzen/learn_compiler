# Research: sources/linux/drivers/comedi/drivers/ni_labpc_isadma.h

## Purpose
This header abstracts optional ISA DMA support for the Lab-PC driver family. It lets callers compile against a stable API whether or not `CONFIG_COMEDI_NI_LABPC_ISADMA` is enabled.

## Important APIs/data structures
- Declares `labpc_init_dma_chan()`, `labpc_free_dma_chan()`, `labpc_setup_dma()`, `labpc_drain_dma()`, and `labpc_handle_dma_status()`.
- When `CONFIG_COMEDI_NI_LABPC_ISADMA` is disabled, each API becomes an inline no-op stub.

## Control flow
The header itself has no runtime logic beyond compile-time selection:
- Enabled builds link to the real implementations in `ni_labpc_isadma.c`.
- Disabled builds compile callers successfully while silently removing DMA behavior.

## Dependencies
- Depends on `struct comedi_device` and `struct comedi_subdevice` declarations from the wider Comedi headers included by callers.
- Serves `ni_labpc.c` and `ni_labpc_common.c` directly.

## Integration points
- This is the compile-time seam between the common Lab-PC logic and optional ISA-DMA support.
- Callers can invoke DMA helpers unconditionally without scattering `#ifdef` logic through the driver family.

## Risks
- No-op stubs make feature loss compile-clean, so runtime behavior changes substantially with config toggles and there is no explicit warning from this header.
- API shape must stay aligned with `ni_labpc_isadma.c`; any signature drift would break both enabled and disabled builds.

## Test/build signals
- Build signal: explicit `#if IS_ENABLED(CONFIG_COMEDI_NI_LABPC_ISADMA)` split.
- There are no tests in a header; the main signal is whether callers build in both config states and behave sensibly when DMA support is compiled out.
