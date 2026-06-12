# Research: sources/linux/drivers/gpu/drm/i915/i915_cmd_parser.c

## Purpose
`i915_cmd_parser.c` implements the software batch-buffer command parser for selected i915 platforms and engines. It validates user batch buffers against command tables, register whitelists, bitmask constraints, and batch-buffer-start rules so safe batches can run with the required privilege behavior while unsafe commands are rejected or left to hardware parsing.

## Important APIs/Data Structures
- Public APIs are `intel_engine_init_cmd_parser()`, `intel_engine_cleanup_cmd_parser()`, `intel_engine_cmd_parser()`, and `i915_cmd_parser_get_version()`.
- `struct drm_i915_cmd_descriptor` describes one special command: opcode/mask, length encoding, flags, register operand location, and up to three bitmask checks.
- `struct drm_i915_cmd_table` groups descriptors per engine/platform.
- `struct drm_i915_reg_descriptor` and `struct drm_i915_reg_table` define whitelisted MMIO registers, optionally with allowed write mask/value pairs.
- `struct cmd_node` is used to hash command descriptors in `engine->cmd_hash`.
- Static tables cover Gen7 common/render/video/VECS/BLT, Haswell additions, and Gen9 BLT parser requirements.

## Control Flow
1. Engine initialization enables parsing only for Gen7 engines and Gen9 copy engines, selects command and register tables by engine class/platform, validates table sort order, builds the command hash, sets parser flags, and fails if a required parser could not be enabled.
2. Cleanup frees hashed command nodes when parser use is active.
3. `intel_engine_cmd_parser()` copies the source batch into a shadow object, optionally allocates a jump whitelist, computes canonical source/shadow addresses, and scans command by command until `MI_BATCH_BUFFER_END`.
4. Each command is found from the previous descriptor, hash table, or default length decoder. The parser validates length, rejects forbidden commands, checks register whitelist and masked write values, and enforces command-specific bit constraints.
5. `MI_BATCH_BUFFER_START` receives special handling: recursive starts must remain inside the original batch, target previously executed commands unless self-jumping, and are rewritten to the shadow address.
6. Trampoline mode can terminate the privileged shadow batch and, for valid-but-unsafe batches, chain to the original non-secure batch for hardware parsing.
7. The shadow object is flushed/unmapped and temporary whitelist storage is freed.

## Dependencies
- Uses GT engine definitions, GPU command/register constants, engine flags, GEM object mapping/cache helpers, WC memcpy support, and VMA offsets.
- Uses Linux highmem page mapping and DRM cache flushing helpers.
- Depends on platform macros such as `GRAPHICS_VER()`, `IS_HASWELL()`, and engine classes.

## Integration Points
- Engine setup code calls `intel_engine_init_cmd_parser()` and cleanup during engine teardown.
- Execbuffer or request-building paths call `intel_engine_cmd_parser()` to validate/copy user batches into shadow VMAs before execution.
- Userspace can query parser capability/version through `i915_cmd_parser_get_version()`.
- The parser's shadow batch behavior interacts with hardware command parsing, secure/non-secure batch flags, and batch-buffer trampoline handling.

## Risks
- This is security-sensitive: descriptor omissions, incorrect register whitelist entries, or wrong length decoding can grant privileged register or memory access.
- Command tables and register tables must remain sorted; initialization rejects unsorted tables.
- Recursive batch handling depends on the jump whitelist to avoid jumping into unvalidated commands.
- `copy_batch()` must handle cache coherency correctly for WB/WC mappings and partial cacheline flushing.
- Trampoline fallback intentionally converts some `-EACCES` results to success after chaining to the original batch; changes here affect userspace compatibility and privilege boundaries.

## Test/Build Signals
- Build tests should cover Gen7, Haswell, and Gen9 BLT configurations.
- Parser unit/IGT tests should exercise rejected privileged commands, allowed whitelisted registers, masked register writes, GGTT/global-memory bit rejection, command length overruns, missing BBE, recursive BB_START targets, trampoline fallback, and parser version reporting.
- Runtime signal is `i915_cmd_parser_get_version()` returning `10` when at least one UABI engine uses the parser and `0` otherwise.
