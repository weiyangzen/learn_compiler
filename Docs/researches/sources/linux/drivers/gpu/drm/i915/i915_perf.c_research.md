# Research: sources/linux/drivers/gpu/drm/i915/i915_perf.c

## Purpose
`i915_perf.c` implements the i915-specific performance stream interface exposed through `DRM_I915_PERF_OPEN` and stream file operations. Its main backend is OA/OAR/OAM metrics capture: it validates userspace properties, programs observability registers, allocates and drains the OA circular buffer, exposes dynamic metric configurations, and wires sysctl limits for privilege and sample-rate policy.

## Important APIs/data structures
- Public entry points are `i915_perf_init`, `i915_perf_fini`, `i915_perf_register`, `i915_perf_unregister`, `i915_perf_open_ioctl`, `i915_perf_add_config_ioctl`, `i915_perf_remove_config_ioctl`, `i915_perf_ioctl_version`, `i915_perf_sysctl_register`, `i915_perf_sysctl_unregister`, `i915_oa_init_reg_state`, and `i915_perf_oa_timestamp_frequency`.
- `struct perf_open_properties` is the validated, internal form of `drm_i915_perf_open_param` property pairs. It tracks context selection, OA format, metric-set id, periodic exponent, polling period, preemption hold, target OA engine, and optional SSEU state.
- `struct i915_perf_stream` is allocated per anon-inode stream fd and owns the selected engine, uncore path, stream ops, OA config, pinned context, OA buffer state, wait queue, timer, and locks.
- `struct i915_oa_config` stores a metric configuration made of mux, boolean, and flex register arrays. Configs are reference-counted with `kref`, indexed in `perf->metrics_idr`, and optionally advertised in sysfs under the metrics kobject.
- `struct i915_oa_ops` holds generation-specific hooks for register validation, metric-set enable/disable, OA enable/disable, OA buffer reads, and tail pointer reads.

## Control flow
- Initialization selects generation/platform operations, initializes GT perf locks, metrics idr, rate limiters, NOA programming delay, engine OA groups, and supported OA formats. Registration later creates the `metrics` sysfs kobject so userspace can discover configs.
- `i915_perf_open_ioctl` checks open flags, copies and validates property pairs in `read_properties_unlocked`, locks the target GT perf mutex, and calls `i915_perf_open_ioctl_locked`.
- The locked open path resolves a single context when requested, applies privilege checks, allocates `i915_perf_stream`, calls `i915_oa_stream_init`, creates an anon inode fd, optionally enables the stream, and pins a DRM device reference until fd release.
- `i915_oa_stream_init` validates combined OA state, enforces exclusive use of an OA group, resolves the OA format and metric config, pins context identity when needed, allocates NOA wait and OA buffer resources, takes engine PM and forcewake references, enables the metric set synchronously, and initializes stream lock/timer/waitqueue state.
- Stream `read` rejects disabled streams and non-OA-report streams, optionally waits on `i915_oa_wait_unlocked`, calls generation-specific OA read code under `stream->lock`, and returns copied bytes or `-EAGAIN` when no data is available.
- OA read paths check status bits, append lost-buffer/lost-report records when needed, walk the OA circular buffer from head to verified tail, filter reports for single-context streams, copy complete records to userspace, clear consumed report markers, and advance the hardware/software head pointer.
- Stream ioctls dispatch enable, disable, and runtime metric config replacement. Release disables/destroys the stream while holding the GT perf mutex and drops the DRM device reference.
- Dynamic OA config add/remove ioctls validate register lists against platform allowlists, create/remove sysfs groups, update the metrics idr, and rely on refcounts so active streams can outlive config removal.

## Dependencies
- Uses DRM/i915 core structures from `i915_drv.h`, GEM context helpers, intel GT/engine PM, uncore MMIO, execlists/LRC context state, RPS/RC6 helpers, GPU command emission, and UAPI structs from `i915_drm.h`.
- Uses Linux primitives including anon inodes, hrtimers, wait queues, kobjects/sysfs, sysctl, idr, kref, RCU, user-copy helpers, mutexes, spinlocks, and runtime PM wakerefs.
- Depends on `i915_perf_types.h` for stream/config/perf state and `i915_perf_oa_regs.h` for OA register definitions.

## Integration points
- DRM ioctls call the open/add/remove/version entry points; the returned stream fd uses local `file_operations`.
- `i915_query.c` reads `perf->metrics_idr` and OA config register arrays for perf config query results.
- LRC/context setup calls `i915_oa_init_reg_state` so active OA state can be reflected into render context images where required.
- Sysfs exposes metrics under the DRM primary device kobject; sysctl exposes `dev/i915/perf_stream_paranoid` and `dev/i915/oa_max_sample_rate`.
- GT engine objects receive `engine->oa_group` pointers during OA group initialization, and GT perf locks serialize exclusive OA stream ownership.

## Risks
- OA buffer handling is race-sensitive: hardware tail updates, CPU visibility of partially landed reports, and userspace reads are coordinated with pointer aging, marker clearing, and a spinlock.
- The OA unit is mostly exclusive and global on many platforms; privilege checks and context filtering are security-critical because raw counters may reveal other workloads.
- Dynamic config validation must stay aligned with platform MMIO allowlists; too broad an allowlist could let userspace program unsafe registers, while too narrow a list breaks tools.
- Error paths combine PM refs, forcewake refs, VMA allocations, context refs, sysfs groups, and idr entries; missed cleanup can leak resources or leave the OA unit programmed.
- Platform workarounds are encoded in several branches, including MTL media C6 gating, CTC shift timestamp frequency, and register masking. New platforms can regress if not represented in ops and format masks.

## Test/build signals
- The file includes `selftests/i915_perf.c` under `CONFIG_DRM_I915_SELFTEST`.
- Build coverage requires the i915 DRM driver, perf UAPI definitions, GT/LRC support, and platform macros used by the generation branches.
- Runtime signals include successful creation of the metrics sysfs directory, valid `DRM_I915_PERF_OPEN` fds, readable OA sample records, working stream enable/disable/config ioctls, and sysctl registration under `dev/i915`.
- Negative-path tests should cover invalid property counts, unsupported formats, duplicate config UUIDs, unsafe register addresses, insufficient privileges, exclusive-stream `-EBUSY`, and small user read buffers returning partial data or `-ENOSPC`.
