# Research: sources/linux/sound/pcmcia/vx/vxpocket.h

## Purpose
This header defines the VXPocket private structure, local operation declarations, and PCMCIA register bit constants used by the VXPocket implementation files.

## Important APIs/Data Structures
- `struct snd_vxpocket` embeds `struct vx_core` as its first field and adds I/O port, mic level, cached `CDSP`/`DIALOG` registers, ALSA card index, and `struct pcmcia_device *`.
- `to_vxpocket()` converts a `struct vx_core *` back to the enclosing VXPocket object.
- `snd_vxpocket_ops` is declared for use by the PCMCIA allocation path.
- `vx_set_mic_boost()`, `vx_set_mic_level()`, and `vxp_add_mic_controls()` are shared between operations and mixer files.
- Register bit macros describe CDSP, MEMIRQ, and DIALOG fields used for reset, source selection, IRQ validation, DMA mode, and Xilinx reprogramming.

## Control Flow
The header has no runtime control flow. It centralizes constants so `vxpocket.c` can allocate the object, `vxp_ops.c` can manipulate hardware registers, and `vxp_mixer.c` can register controls that call low-level setters.

## Dependencies
It depends on the generic VX core header and Linux PCMCIA CIS/device headers. Its structure layout assumes `struct vx_core` remains the first member because `to_vxpocket()` uses `container_of()`.

## Integration Points
Every file in `sound/pcmcia/vx` includes this header. The constants directly encode the hardware contract for register offsets defined in `vxp_ops.c`, while the declarations connect the local compilation units into the composite `snd-vxpocket` module.

## Risks
Changing `struct snd_vxpocket` layout so `core` is no longer embedded would break conversions. Incorrect bit definitions would affect reset, IRQ, DMA, and source-selection behavior across the driver. The same `mic_level` field represents different semantics for different card types.

## Test/Build Signals
Header correctness is signaled by successful compilation of `vxpocket.o`, `vxp_ops.o`, and `vxp_mixer.o`; runtime validation comes indirectly from working firmware load, IRQ acknowledgement, mic controls, and pseudo-DMA transfers.
