# Research: sources/linux/drivers/accel/ethosu/ethosu_gem.c

## Purpose
- Implements Ethos-U DMA-backed GEM allocation and the command-stream BO validator that precomputes region usage and bounds before jobs are submitted to hardware.

## Important APIs/Data Structures
- GEM entry points: `ethosu_gem_create_object()`, `ethosu_gem_create_with_handle()`, `ethosu_gem_cmdstream_create()`.
- Lifetime and mmap helpers: `ethosu_gem_free_object()`, `ethosu_gem_mmap()`.
- Validation machinery: `ethosu_gem_cmdstream_copy_and_validate()`, `cmd_state_init()`, `cmd_to_addr()`, `dma_length()`, `feat_matrix_length()`, `calc_sizes()`, `calc_sizes_elemwise()`.
- Internal parsing state: `struct cmd_state` and its nested DMA, buffer, and feature-matrix records.

## Control Flow
- Generic BO creation allocates a DMA GEM object, stores flags, and publishes a handle.
- Command-stream BO creation allocates a DMA GEM object, copies user commands into the BO while parsing them, and stores a computed `ethosu_validated_cmdstream_info` describing command size, maximum access size per region, and which regions are outputs.
- The validator walks 32-bit commands sequentially, reconstructs 40-bit addresses when the command encoding requires it, updates parser state for IFM/OFM/weight/scale/DMA fields, and validates that each completed operation has enough metadata to compute accessed ranges.

## Dependencies
- Depends on register or opcode definitions from `ethosu_device.h` and BO metadata types from `ethosu_gem.h`.
- Its validation output is consumed later by `ethosu_job.c`.

## Integration Points
- Bridges userspace command-stream upload to safe hardware submission by rejecting malformed region or size combinations before the scheduler sees the job.
- The computed `output_region[]` flags drive implicit reservation-fence write semantics in the scheduler layer.

## Risks
- The parser is effectively a partial software model of the hardware command stream, so opcode drift or overlooked corner cases can either reject valid workloads or permit out-of-bounds region access.
- Some operations, notably `NPU_OP_RESIZE`, are still marked TODO, which implies incomplete validation coverage.

## Test/Build Signals
- Build signals: successful compilation against the Ethos-U opcode definitions and DMA GEM helpers.
- Runtime signals: command-stream BO creation succeeds for valid compiled workloads, rejects malformed streams, and computes region-size bounds that match actual job buffer usage.
