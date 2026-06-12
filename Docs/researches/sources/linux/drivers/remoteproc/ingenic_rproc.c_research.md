# Research: sources/linux/drivers/remoteproc/ingenic_rproc.c

## Purpose
This file implements the Ingenic JZ47xx VPU remoteproc driver. It loads firmware into VPU-accessible memories, controls the AUX interface reset and message interrupts, maps VPU device addresses to kernel virtual addresses, and forwards VPU interrupt messages to the remoteproc virtqueue handler.

## Important APIs/data structures
`struct vpu` is the private state with IRQ, two clocks (`vpu` and `aux`), AUX register base, mapped memory info, and device pointer. `struct vpu_mem_map` defines remote device-address bases for `tcsm0`, `tcsm1`, and `sram`; `struct vpu_mem_info` pairs each map entry with an ioremapped base and length. `ingenic_rproc_ops` exposes prepare, unprepare, start, stop, kick, and da_to_va callbacks.

## Control flow
Probe allocates the rproc, maps the AUX register block and named memory resources, obtains clocks, requests an IRQ with `IRQF_NO_AUTOEN`, and registers the rproc. Prepare enables clocks so firmware can be copied into TCSM. Start enables the IRQ and writes AUX control bits to deassert/reset NMI state and enable message IRQs. Stop disables the IRQ and holds AUX in software reset. Kicks write the virtqueue id to `REG_CORE_MSG`, and inbound interrupts read `REG_AUX_MSG`, acknowledge the message, and call `rproc_vq_interrupt()`.

## Dependencies
The driver depends on platform resources named `aux`, `tcsm0`, `tcsm1`, and `sram`, clock framework, IRQ APIs, I/O accessors, and remoteproc core. It includes `remoteproc_internal.h` for internal remoteproc interfaces.

## Integration points
Device tree matching uses `ingenic,jz4770-vpu-rproc`. The `auto_boot` module parameter feeds `rproc->auto_boot`. Remoteproc core uses `ingenic_rproc_da_to_va()` for firmware loading and rpmsg buffers in local memories.

## Risks
The address check uses `(da + len) < end`, so exact-end accesses are rejected while overflow is not explicitly guarded. Firmware load depends on clocks being enabled before memory writes. Missing or misnamed platform resources fail probe. The interrupt payload is trusted as a vring index and only validated by remoteproc core.

## Test/build signals
Build with the Ingenic platform, clock, IRQ, and remoteproc infrastructure enabled. Runtime signals are successful resource mapping, clock enable during prepare, IRQ request with no auto-enable, clean AUX reset/start writes, successful firmware address translations, and virtqueue interrupts arriving through `vpu_interrupt()`.
