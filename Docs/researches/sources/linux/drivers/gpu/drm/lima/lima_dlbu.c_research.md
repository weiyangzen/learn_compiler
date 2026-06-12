# Research: sources/linux/drivers/gpu/drm/lima/lima_dlbu.c

## Purpose
This file programs the Mali-450 Dynamic Load Balancing Unit, which distributes PP tile work across multiple pixel processors.

## Important APIs/Data Structures
Local helpers `dlbu_write` and `dlbu_read` access DLBU registers. Public APIs enable/disable PP masks, write per-job DLBU registers, and perform lifecycle init/resume/fini/suspend. Initialization uses `lima_device.dlbu_dma` and reserved virtual address `LIMA_VA_RESERVE_DLBU`.

## Control Flow
Enable builds a mask from the first `num_pp` PP processors in the PP pipe and writes it to `LIMA_DLBU_PP_ENABLE_MASK`. Disable writes a zero mask. `lima_dlbu_set_reg` copies four userspace-provided frame values into DLBU control registers. Hardware init programs the master tile-list physical address and reserved GPU virtual address.

## Dependencies
It depends on Lima device topology, `lima_vm.h` for reserved VA constants, and `lima_regs.h` for register offsets.

## Integration Points
`lima_device.c` allocates the write-combined DLBU page on Mali-450 and initializes this IP. `lima_pp.c` enables DLBU for Mali-450 PP broadcast jobs when the submitted frame requests `use_dlbu`.

## Risks
The physical address is ORed with `1`, so address alignment and hardware flag semantics matter. The code trusts the PP pipe processor ordering and submitted DLBU register array. Empty suspend/fini functions rely on device power management for cleanup.

## Test/Build Signals
Build validates constants and prototypes. Runtime signals include successful Mali-450 PP jobs with `use_dlbu`, correct tile distribution, and no faults at `LIMA_VA_RESERVE_DLBU`.
