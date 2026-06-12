# Research: sources/linux/drivers/gpu/drm/xe/xe_eu_stall.c

## Purpose
`xe_eu_stall.c` implements EU stall observation streams. It lets privileged users open an anonymous fd for a GT, enable hardware sampling into per-XeCore circular buffers, poll/read records, and disable/close the stream.

## Important APIs/data structures
Public APIs include `xe_eu_stall_init()`, `xe_eu_stall_stream_open()`, `xe_eu_stall_get_sampling_rates()`, `xe_eu_stall_get_per_xecore_buf_size()`, and `xe_eu_stall_data_record_size()`. Internal state includes `struct xe_eu_stall_gt`, `struct xe_eu_stall_data_stream`, `struct per_xecore_buf`, and per-platform packed record formats for PVC, Xe2, and Xe3p.

## Control flow
GT init allocates per-GT stream state and an ordered polling workqueue when the platform supports EU stall monitoring. Open parses user extensions for sample rate, wait-report count, and GT ID, enforces perfmon permission, allows only one stream per GT, allocates a GGTT-mapped system BO split per XeCore, and returns an anon inode fd. Enable takes runtime PM and render forcewake, initializes read pointers from hardware write pointers, clears stale drop bits, programs sampling control/base registers, and starts delayed polling. Polling reads hardware write pointers, updates per-XeCore write offsets, tracks overflow/drop bits, and wakes readers when enough records are present. Read copies aligned records from circular buffers to userspace, updates hardware read pointers, and reports `-EIO` once per detected data-drop episode.

## Dependencies
The file depends on anon inode/file/poll APIs, DRM device refs, Xe BO/GGTT mapping, runtime PM, forcewake, MCR register access, GT topology/steering, observation permission, tracepoints, workarounds, and EU-stall register definitions.

## Integration points
Observation IOCTL dispatch calls `xe_eu_stall_stream_open()`. GT initialization calls `xe_eu_stall_init()`. Runtime PM and forcewake keep the sampling hardware accessible while enabled.

## Risks
Only one active stream per GT is supported. Buffer pointers use an extra overflow bit and must remain power-of-two aligned. Enable currently queues polling even if stream enable returns an error. Very small user read buffers can leave data pending while `pollin` is cleared. Drop-bit semantics differ between PVC and Xe2+.

## Test/build signals
Build signals include packed record layout and register macro availability. Runtime signals include anon fd creation, `poll()` readiness, aligned `read()` sizes, `-EACCES` without perfmon permission, `-EBUSY` for duplicate streams, and `-EIO` on hardware data drop.
