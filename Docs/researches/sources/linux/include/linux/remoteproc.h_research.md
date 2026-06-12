# Research: sources/linux/include/linux/remoteproc.h

## Purpose
This header defines the Linux remote processor framework interface. It describes firmware resource tables, resource entry formats, remote processor lifecycle operations, memory entries, states, crash/coredump handling, virtio vring support, and the public allocation/boot/shutdown API.

## Important APIs/data structures
Key firmware structures are `resource_table`, `fw_rsc_hdr`, `fw_rsc_carveout`, `fw_rsc_devmem`, `fw_rsc_trace`, `fw_rsc_vdev_vring`, and `fw_rsc_vdev`. Framework structures include `rproc_ops`, `rproc`, `rproc_mem_entry`, `rproc_subdev`, `rproc_vring`, `rproc_vdev`, and `rproc_dump_segment`. Enums define resource types, processor states, crash types, coredump modes, and features.

## Control flow
A platform driver allocates an `rproc`, provides `rproc_ops`, registers it, and then boots, attaches, detaches, or shuts it down. Firmware parsing discovers resource entries; carveouts and mappings are allocated or mapped before load/start; virtio resources create vdevs and vrings; crashes move through report, coredump, recovery, or attach flows.

## Dependencies
It includes types, mutexes, virtio, cdev, completion, idr, and Open Firmware headers. Implementations depend on firmware loading, DMA/IOMMU, platform devices, debugfs, workqueues, and virtio infrastructure.

## Integration points
It integrates SoC-specific remoteproc drivers with firmware resource tables, RPMsg/virtio, reserved memory, coredump collection, sysfs/debugfs, and crash recovery. Vendor headers in `include/linux/remoteproc/` build on this framework.

## Risks
Firmware-provided addresses and devmem mappings are security-sensitive. Incorrect lifecycle state transitions can leave remote firmware running with stale mappings. Resource-table format changes must preserve packed layout and enum indexing assumptions.

## Test/build signals
Signals include remoteproc core and platform-driver builds, firmware parse/load tests, boot/shutdown and attach/detach cycles, virtio/RPMsg enumeration, carveout cleanup, crash recovery, coredump generation, and IOMMU fault paths.
