# Research: sources/linux/drivers/gpu/drm/lima/lima_device.c

## Purpose
This file initializes and tears down the Lima hardware device: clocks, reset, regulator, VM address space, MMIO, hardware IP blocks, GP/PP scheduler pipes, DLBU memory, error dump state, and runtime PM suspend/resume.

## Important APIs/Data Structures
`struct lima_ip_desc` describes each IP block's name, IRQ name, per-GPU mandatory status, register offsets, and lifecycle callbacks. `lima_ip_desc[]` maps PMU, L2, GP, PP, MMU, DLBU, bcast, and broadcast PP/MMU IPs for Mali-400/450. Public APIs are `lima_device_init`, `lima_device_fini`, `lima_device_suspend`, `lima_device_resume`, and `lima_ip_name`.

## Control Flow
Init sets DMA constraints, enables clocks/reset and regulator, creates an empty VM, sets VA range and allocates DLBU memory for Mali-450, maps the main MMIO resource, initializes every IP descriptor, creates GP and PP scheduler pipes, initializes dump/error structures, and logs clock rates. Pipe init attaches the right L2, MMU, processor, broadcast, and DLBU-capable IPs before installing GP/PP task callbacks. Fini reverses this order, frees error tasks and DLBU memory, releases VM/regulator/clocks, and finalizes pipes/IPs. Resume powers clocks/regulator, resumes IPs, and resumes devfreq; suspend refuses while scheduler credits indicate active work, suspends devfreq/IPs, then powers off regulator/clocks.

## Dependencies
It depends on Linux regulator, reset, clock, DMA mapping, platform resource APIs, and Lima GP/PP/MMU/PMU/L2/DLBU/bcast/VM/devfreq modules.

## Integration Points
`lima_drv.c` allocates `struct lima_device`, sets GPU id from DT, and calls device init/fini and PM hooks. Every hardware block file supplies lifecycle callbacks used by the descriptor table.

## Risks
Optional IP handling depends on per-GPU `must_have` flags and offsets; bad DT IRQs or absent optional IPs alter available processor count. Error unwinding must match partial initialization order. Runtime suspend returns `-EBUSY` when scheduler credits remain, so scheduler accounting correctness affects power management.

## Test/Build Signals
Build validates all Lima module interfaces. Runtime signals include MMIO mapping, IP version logs, correct PP count, successful GP/PP pipe init, devfreq resume, and clean runtime suspend with no active tasks.
