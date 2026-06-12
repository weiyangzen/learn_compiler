# Research: sources/linux/drivers/gpu/ipu-v3/ipu-ic.c

## Purpose
This file controls the IPUv3 Image Converter. It manages IC tasks for encoder preprocessing, viewfinder preprocessing, and post-processing; programs resize coefficients and color conversion TPMEM; configures IC-related IDMAC dimensions, bursts, rotation, and flips; and reference-counts IC/IRT module enables.

## Important APIs/Data Structures
- `struct ic_task_regoffs` maps each IC task to resize/control registers and TPMEM CSC offsets.
- `struct ic_task_bitfields` maps each task to `IC_CONF` enable, rotation, combine, and CSC bits.
- `struct ipu_ic` stores task identity, register/bitfield descriptors, input/graphics/output colorspaces, graphics/rotation flags, in-use state, and private pointer.
- `struct ipu_ic_priv` stores IC and TPMEM bases, spinlock, owning IPU, module use count, IRT use count, and task array.
- Exported APIs include `ipu_ic_task_enable()`, `ipu_ic_task_disable()`, `ipu_ic_task_init()`, `ipu_ic_task_idma_init()`, `ipu_ic_enable()`, `ipu_ic_disable()`, `ipu_ic_get()`, `ipu_ic_put()`, and `ipu_ic_dump()`.

## Control Flow
Initialization maps the IC register block and TPMEM area, fills task descriptors, and stores private state in `ipu->ic_priv`. `ipu_ic_get()` returns one task object if not already in use.

Task initialization computes or accepts resize coefficients, writes the task resize register, stores colorspace state, and writes CSC parameters through `init_csc()`. IDMAC initialization validates burst size, translates rotation via `bitrev8()`, chooses per-channel register fields for the associated IC output/input channel, writes dimensions, burst mode, rotation, and flip bits. Enabling a task sets the task enable bit, optional rotation bit, CSC bits if colorspaces differ, and combine/graphics CSC bits if graphics input is active. Module enable/disable reference-counts `IPU_CONF_IC_EN`; rotation use also toggles the IRT module path.

## Dependencies
The file depends on Linux type/init/errno/spinlock/bitrev/I/O/size helpers and `ipu-prv.h`. It consumes CSC structures produced by `ipu-ic-csc.c`, channel definitions from the IPU headers, and common module enable/disable helpers.

## Integration Points
The queued image converter is the main in-tree user in this work item: it acquires IC tasks, initializes resizer/CSC per tile, configures IDMAC channels, and enables/disables the task around conversions. Capture/display clients can also use IC preprocessing tasks. FSU linking in `ipu-common.c` connects IC outputs to rotation channels when needed.

## Risks
- Resize constraints are strict: input must be at most 4096, output at most 1024, and downscale no more than 4:1.
- `calc_resize_coeffs()` divides by `out_size - 1`; callers must not pass output dimensions of 1.
- `ipu_ic_task_idma_init()` accepts only specific IPU channel numbers; unsupported channels return `-EINVAL`.
- Task enable logic depends on cached colorspace and graphics state; stale state can enable unneeded CSC or miss required CSC.
- `ipu_ic_get()` ownership must be paired with `ipu_ic_put()` because concurrent task users share common IC registers.

## Test/Build Signals
Build coverage comes from `ipu-ic.o`. Runtime signals include successful image conversion and scaling, valid CSC output, no resize error logs for supported dimensions, correct rotation/flip behavior, and balanced IC/IRT module use counts visible through debug traces and `ipu_ic_dump()`.
