# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fault/priv.h

## Purpose
Defines the private Nouveau fault-subdevice contract: fault-buffer objects, chipset function hooks, interrupt/event state, and the user fault-buffer object factory declaration.

## Important APIs/Data Structures
Data/function tables and macros:
- `__NVKM_FAULT_PRIV_H__`
- `nvkm_fault_buffer`
- `nvkm_fault`

## Control Flow
This header does not execute code, but it shapes the control path used by `base.c`, `user.c`, and chipset files: constructors bind an `nvkm_fault_func`, oneinit registers interrupts, init/fini arm buffers, and buffer IRQs publish pending events.

## Dependencies
Local includes and kernel/Nouveau headers used here: `subdev/fault.h`, `core/event.h`, `core/object.h`

## Integration Points
The declarations connect GP100/GV100 shared helpers, TU102-style interrupt setup, `nvkm_event` delivery, `nvkm_object` user mapping, MMU memory, and FIFO fault reporting.

## Risks
The hook table is hardware-facing; mismatching `buffer.nr`, entry size, pin/init/fini callbacks, or user repeat-pointer index can expose the wrong fault buffer or leave interrupts armed during teardown.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
