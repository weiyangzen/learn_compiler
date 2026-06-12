# Research: sources/linux/drivers/crypto/bcm/util.c

## Purpose
`util.c` provides Broadcom crypto support routines that are shared by the SPU-M and SPU2 backends: scatterlist navigation and copying, request SG assembly, software hashing fallback, algorithm naming, debugfs statistics output, and CCM integer formatting.

## Important APIs/data structures
- Scatterlist helpers:
  - `spu_sg_at_offset()`
  - `sg_copy_part_to_buf()`
  - `sg_copy_part_from_buf()`
  - `spu_sg_count()`
  - `spu_msg_sg_add()`
- Counter helper `add_to_ctr()` increments a 128-bit big-endian counter with carry from low to high 64-bit halves.
- Software digest helper `do_shash()` allocates a synchronous hash transform, optionally sets a key, hashes up to two buffers, and returns the digest.
- Debug-only scatterlist dump `__dump_sg()`.
- Presentation helpers `spu_alg_name()` and `format_value_ccm()`.
- Debugfs path:
  - `spu_debugfs_read()`
  - `spu_setup_debugfs()`
  - `spu_free_debugfs()`
- Local `struct sdesc` wraps `struct shash_desc` with variable-length transform context storage.

## Control flow
The SG helpers support higher-level request assembly. `spu_sg_at_offset()` locates the scatterlist node and offset corresponding to a byte position; `spu_sg_count()` builds on that to count how many entries cover a requested span; `sg_copy_part_to_buf()` and `sg_copy_part_from_buf()` move subranges to or from linear buffers; and `spu_msg_sg_add()` copies SG entry metadata into another SG list while tracking partial consumption through updated pointer and skip outputs.

`do_shash()` is a full synchronous fallback path: allocate the named shash transform, allocate a matching descriptor buffer, optionally set the key, initialize, update with `data1`, optionally update with `data2`, finalize into `result`, then free both objects. It is explicitly safe from recursive self-selection because the Broadcom driver registers only asynchronous algorithms.

The debugfs control flow is read-only. `spu_setup_debugfs()` creates a module-named directory and a `stats` file if debugfs is available. Reads of that file enter `spu_debugfs_read()`, which snapshots per-device counters from `iproc_priv` and `struct bcm_device_private`, formats algorithm counts using `spu_alg_name()`, `hash_alg_name[]`, and `aead_alg_name[]`, and for SPU-M hardware also reads FIFO watermark registers. `spu_free_debugfs()` removes the tree.

## Dependencies
- Includes `cipher.h` and `util.h`, and through them the generic SPU definitions in `spu.h`.
- Uses kernel subsystems for scatterlists, crypto shash, DMA-visible device statistics, debugfs, and MMIO register reads.
- Relies on Broadcom-private globals and types such as `iproc_priv`, `struct bcm_device_private`, `SPU_OP_*`, and `SPU_TYPE_SPUM` from other driver files.

## Integration points
- Called by Broadcom request-construction code to splice payload scatterlists and to hash in software when hardware behavior requires it.
- Supplies debugfs observability for the overall Broadcom crypto driver rather than only one backend.
- `format_value_ccm()` is used by SPU-M CCM IV generation in `spu.c`.
- Algorithm naming helpers connect backend enum values to user-visible stats output.

## Risks
- `spu_msg_sg_add()` updates caller-owned SG pointers and skip state as side effects; misuse can corrupt multipart request assembly.
- `do_shash()` assumes named software shash implementations are available. Failure paths are handled, but missing algorithms would surface only at runtime.
- The debugfs reader depends on many external counters and register mappings; if the surrounding device state is only partially initialized, the file could become misleading or fragile.
- `add_to_ctr()` assumes a 128-bit counter layout stored as two adjacent big-endian `u64` values; callers must not pass shorter or differently ordered buffers.

## Test/build signals
- Scatterlist helpers have straightforward return/error signals and extensive debug logging when enabled.
- `do_shash()` emits explicit `pr_err()` diagnostics on allocation, setkey, init, update, or final failures.
- The debugfs `stats` file is a practical runtime validation point for algorithm registration and traffic/accounting behavior.
