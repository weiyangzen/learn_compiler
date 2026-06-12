# Research: sources/linux/drivers/comedi/drivers/ni_labpc_cs.c

## Purpose
This file is the PCMCIA transport wrapper for the DAQCard-1200 variant of the Lab-PC family. It supplies board metadata, enables PCMCIA resources, and delegates actual device behavior to the shared Lab-PC core.

## Important APIs/data structures
- `labpc_cs_boards[]` contains the single supported `daqcard-1200` board description.
- `labpc_cs_auto_attach()` sets `dev->board_ptr`, enables PCMCIA resources, verifies IRQ availability, and calls `labpc_common_attach()`.
- `labpc_cs_detach()` pairs `labpc_common_detach()` with `comedi_pcmcia_disable()`.

## Control flow
- PCMCIA probe uses `comedi_pcmcia_auto_config()`.
- Auto-attach enables I/O and IRQ resources, stores the assigned I/O base, requires `link->irq`, and then enters the shared Lab-PC attach path with `IRQF_SHARED`.
- Detach first tears down the common Lab-PC layer and then disables the PCMCIA function.

## Dependencies
- Depends on `comedi_pcmcia.h` for transport/resource management.
- Depends on `ni_labpc.h` and, by delegation, on `ni_labpc_common.c`.

## Integration points
- Registered as `ni_labpc_cs` on the Comedi side and `daqcard-1200` on the PCMCIA side.
- The only board capability differences are expressed through the local `labpc_boardinfo` entry; all behavior after that is common Lab-PC logic.

## Risks
- Attach hard-fails if the PCMCIA stack does not provide an IRQ, because the shared Lab-PC flow expects interrupt-driven behavior for this transport.
- This wrapper assumes the DAQCard-1200 matches Lab-PC-1200 semantics closely enough for the shared core.

## Test/build signals
- Build signal: PCMCIA module with one manufacturer/card ID.
- Runtime signal: successful attach requires both auto-assigned I/O and a valid IRQ.
- No local tests exist; confidence is tied to whether `labpc_common_attach()` succeeds under PCMCIA resources.
