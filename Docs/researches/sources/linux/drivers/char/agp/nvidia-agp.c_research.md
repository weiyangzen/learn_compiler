# Research: sources/linux/drivers/char/agp/nvidia-agp.c

## Purpose
`nvidia-agp.c` is the AGPGART host bridge driver for NVIDIA nForce/nForce2 chipsets. It configures aperture/GART state across multiple companion PCI functions, manages a chipset-specific TLB flush path, and handles the sub-64 MiB aperture quirk that prevents reuse of fully generic insert/remove helpers.

## Important APIs and Data Structures
- `nvidia_private` stores companion device pointers, a temporary aperture mapping used for flushes, active-entry counts, page offset for small apertures, and a write-buffer-control mask.
- Key routines are `nvidia_fetch_size()`, `nvidia_configure()`, `nvidia_cleanup()`, `nvidia_insert_memory()`, `nvidia_remove_memory()`, and `nvidia_tlbflush()`.
- `nvidia_init_iorr()` programs AMD K7 IORR MSRs so the aperture region gets the required memory type.
- `nvidia_driver` is the bridge descriptor passed into the generic AGP core.

## Control Flow
- Probe locates three companion PCI devices on fixed bus/function numbers, verifies AGP capability on the host bridge, selects chipset-specific `wbc_mask`, allocates an AGP bridge object, and registers it with `agp_add_bridge()`.
- `nvidia_configure()` writes aperture size, aperture base/limit into secondary devices, sets up ATTBASE directory pointers, enables GART/TLB behavior, programs IORRs, and ioremaps a small chunk of the aperture for flush walks.
- Insert/remove validate type and bounds, then program GATT entries at `pg_offset + pg_start` rather than directly at `pg_start`, because 32 MiB apertures still consume a 64 KiB directory and occupy only part of that space.
- TLB flushing first optionally triggers a chipset write-buffer flush via config space polling, then touches pages in the mapped aperture twice to force translation cache eviction.

## Dependencies
- Depends on AGP core helpers from `generic.c`, PCI config access, MSR access for IORRs, jiffies-based timeout logic, and I/O remapping.
- Relies on `agp_memory_reserved` exported by the generic AGP backend.

## Integration Points
- Most page allocation, GATT allocation, and AGP mode negotiation are delegated to shared AGP core helpers.
- The driver's special logic is concentrated in chipset register programming and the offset-aware GATT insertion/removal path.

## Risks
- The fixed companion-device discovery logic is brittle and topology-specific.
- IORR programming is platform-specific and assumes AMD K7 semantics; failure there prevents correct aperture caching behavior.
- The manual aperture-read flush path is non-obvious and hardware-specific, which makes it a likely regression point.

## Test/Build Signals
- Successful runtime probe requires finding all secondary devices and AGP capability; otherwise the driver bails out early.
- Resume simply reruns `nvidia_configure()`, so suspend/resume correctness depends on configuration side effects being complete.
- There are no self-tests; probe logs, successful bridge registration, and lack of TLB flush timeout messages are the main signals.
