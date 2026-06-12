# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d6cbc002171e_0001: lines 1-9405
- chunk_133a46af4c39_0002: lines 9406-18575
- chunk_68c2ee7ab5d2_0003: lines 18576-27145
- chunk_683ebeac0149_0004: lines 27146-36263
- chunk_472cc99581fc_0005: lines 36264-43543

## Synthesized Findings

### chunk_d6cbc002171e_0001 lines 1-9405

# Chunk Research: chunk_d6cbc002171e_0001

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`
Line range: 1-9405

## Scope

This chunk is the opening slice of an auto-generated Gaudi2 ASIC register-address header for `DCORE0_SYNC_MNGR_OBJS`, prototype `SOB_OBJS`. It contains the license/generation banner, the include guard, the block heading, and the first 4,692 sync object register address macros:

- `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_0` at `0x4100000`
- through `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_4691` at `0x410494C`

The visible sequence is linear and 32-bit-register aligned: `SOB_OBJ_N = 0x4100000 + (N * 4)`. The next macro, `SOB_OBJ_4692`, starts immediately after this chunk at line 9407, so this range ends cleanly after a complete macro definition but in the middle of the larger SOB register array.

## APIs And Data Defined

- Defines the include guard `ASIC_REG_DCORE0_SYNC_MNGR_OBJS_REGS_H_`.
- Exposes preprocessor constants for memory-mapped Gaudi2 dcore0 sync manager SOB registers.
- Provides register addresses only; there are no C declarations, functions, types, inline helpers, or storage objects in this chunk.
- The macro naming convention is `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_<index>`, matching the broader HabanaLabs register header convention where `mm*` symbols are raw device register offsets.
- The chunk covers SOB indexes `0..4691`. The complete SOB region continues later to `SOB_OBJ_8191`, and `gaudi2P.h` derives `DCORE_NUM_OF_SOB` from `SOB_OBJ_8191` and `SOB_OBJ_0`.

## Control Flow

There is no executable control flow in this header chunk. Runtime control flow reaches these constants through Gaudi2 driver code that computes sync object offsets from SOB IDs:

- Reset paths write zero to `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_0 + sob_id * 4`.
- Monitor setup paths program monitor payload addresses to target a SOB address, commonly `CFG_BASE + mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_0 + sob_offset`.
- Completion paths write increment/decrement payloads into SOB registers using masks from sync manager object mask headers.
- Polling and test queue paths read or poll SOB addresses computed from the base macro plus a queue-derived SOB offset.

Most consumers use `SOB_OBJ_0` as a base and compute offsets dynamically rather than naming individual `SOB_OBJ_N` macros. The per-index macros still define the authoritative generated address map and are used by size/range calculations elsewhere.

## State And Data Effects

- This chunk itself has no state effects; it only defines constants for build-time substitution.
- The underlying hardware registers represent Gaudi2 sync objects. Driver writes can reset SOB state, increment or decrement counters, and trigger monitor/completion behavior depending on payload bits.
- SOB payload layout is not defined in this chunk. Related masks define visible fields such as `VAL`, `LONG_SOB`, `TRACE_EVICT`, and `INC`; Gaudi2-local masks also add a `SIGN` bit used for decrement payloads.
- Correct state behavior depends on preserving the 4-byte stride and index-to-address relationship. A wrong address shifts sync operations to the wrong hardware object, which can corrupt queue completion, MSI-X doorbell, decoder interrupt, KDMA, or test queue synchronization.

## Dependencies

- Included indirectly by broader Gaudi2 register headers used from `gaudi2P.h`, `gaudi2.c`, and related Gaudi2 driver files.
- Address block base is also represented as `mmDCORE0_SYNC_MNGR_OBJS_BASE` in `gaudi2_blocks_linux_driver.h`.
- Field definitions for SOB payloads live in `dcore0_sync_mngr_objs_masks.h`, including `DCORE0_SYNC_MNGR_OBJS_SOB_OBJ_VAL_MASK`, `LONG_SOB_MASK`, `TRACE_EVICT_MASK`, and `INC_MASK`.
- Additional Gaudi2 driver-local SOB sign field definitions live in `gaudi2_masks.h`.
- Register access depends on common HabanaLabs helpers/macros such as `WREG32`, `RREG32`, `FIELD_PREP`, `lower_32_bits`, `upper_32_bits`, `CFG_BASE`, and `DCORE_OFFSET`.
- Consumers depend on device properties such as `first_available_user_sob`, reserved SOB IDs, queue IDs, monitor IDs, and dcore counts defined outside this chunk.

## Risks And Invariants

- This is marked auto-generated and should not be manually edited without the generator/source register database.
- The main invariant is address arithmetic: every visible macro advances by exactly 4 bytes from the previous one.
- The visible range is only part of the full SOB array. Code that assumes this chunk contains all SOB definitions would undercount; the complete dcore0 SOB span runs through `SOB_OBJ_8191`, followed by monitor payload registers.
- Consumers often compute `SOB_OBJ_0 + sob_id * sizeof(u32)` directly. Bounds checking is therefore enforced by higher-level SOB allocation/reservation logic, not by these macros.
- Several driver paths use SOB IDs derived from queues, decoders, KDMA completion, and user-visible resources. Any mismatch between allocated SOB IDs and this register map can produce silent synchronization failures rather than compile-time errors.
- Security and memory clear paths compute ranges from later symbols such as `MON_PAY_ADDRL_0` and from `DCORE_OFFSET`. Those symbols are outside this chunk, so local inspection alone cannot validate the full protected or cleared register span.

## Unresolved Cross-Chunk References

- `SOB_OBJ_4692..SOB_OBJ_8191` continue after this chunk and are required to validate the complete SOB object array.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0`, monitor status/config/arm registers, and `SM_SEC_0` are outside this chunk but are used with `SOB_OBJ_0` for range sizing, monitor programming, and security configuration.
- The generated source or register database for this header is not visible here.
- The full include graph that brings this header into `gaudi2_regs.h` and `gaudi2P.h` is outside the chunk.
- Runtime validation of SOB IDs, reserved SOB ranges, and user SOB allocation lives in Gaudi2 driver code outside this source range.


### chunk_133a46af4c39_0002 lines 9406-18575

# Chunk Research: chunk_133a46af4c39_0002

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`  
Line range: 9406-18575

## Scope and Purpose

This chunk is a middle slice of the auto-generated Gaudi2 DCORE0 sync manager object register map. The file header outside this chunk identifies the source as generated hardware register definitions for `DCORE0_SYNC_MNGR_OBJS` with prototype `SOB_OBJS`; this slice contains only preprocessor `#define` constants and no executable C, structs, enums, functions, or inline helpers.

The visible definitions cover:

- The tail of the 8192-entry sync object register array: `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_4692` through `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_8191`.
- The beginning of the 2048-entry monitor payload low-address register array: `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0` through `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_1084`.

All visible addresses are 32-bit MMIO register offsets in a single contiguous DCORE0 sync-manager object address space. The slice crosses the exact boundary from SOB object registers ending at `0x4107FFC` to monitor payload low-address registers beginning at `0x4108000`.

## APIs and Exports

This chunk exports macro constants consumed by driver code through `gaudi2_regs.h`, which includes this generated register header. The visible macro families are regular indexed arrays:

- `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_N`: sync object register `N`. In this chunk `N` runs from 4692 to 8191. The visible formula is `0x4100000 + 4 * N`, ending with `SOB_OBJ_8191 = 0x4107FFC`.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_N`: monitor payload address low register `N`. In this chunk `N` runs from 0 to 1084. The visible formula is `0x4108000 + 4 * N`, ending in this chunk with `MON_PAY_ADDRL_1084 = 0x41090F0`.

The chunk does not define bit fields for the registers. Those are provided by the paired masks header:

- `DCORE0_SYNC_MNGR_OBJS_SOB_OBJ_VAL_MASK`, `LONG_SOB_MASK`, `TRACE_EVICT_MASK`, and `INC_MASK` describe writable fields in SOB object registers.
- `DCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_ADDRL_MASK` covers all 32 bits of the monitor payload low address register.
- The HabanaLabs Gaudi2-specific `gaudi2_masks.h` also adds sign-field helpers for SOB object values.

Because the macros are plain constants, the API contract is compile-time substitution. Callers normally do not use the individual high-numbered macros directly; they derive offsets from base macros such as `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_0` and `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0`, with this chunk providing the generated symbolic coverage and the terminal `SOB_OBJ_8191` constant used for sizing.

## Control Flow

There is no runtime control flow in this chunk. The only flow-relevant structure is the generated ordering of address constants:

1. The prior chunk starts the `SOB_OBJ` macro sequence at `SOB_OBJ_0`.
2. This chunk continues the sequence from `SOB_OBJ_4692` at `0x4104950`.
3. The SOB sequence increments monotonically by 4 bytes per index until `SOB_OBJ_8191` at `0x4107FFC`.
4. The next line begins `MON_PAY_ADDRL_0` at `0x4108000`, so the monitor payload low-address array immediately follows the SOB array without a gap.
5. This chunk continues `MON_PAY_ADDRL` through `MON_PAY_ADDRL_1084` at `0x41090F0`; later chunk content continues the same family through `MON_PAY_ADDRL_2047`.

Driver control flow that depends on these constants appears in Gaudi2 runtime code outside this header. Examples visible from repository references include computing SOB counts from `SOB_OBJ_8191 - SOB_OBJ_0`, initializing monitor payload addresses with `WREG32(mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0 + mon_offset, ...)`, and sizing SOB mapping regions as `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0 - mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_0`.

## State and Data Model

The chunk models hardware state, not software-owned state:

- SOB object registers hold synchronization object values and modifier bits. The associated masks indicate value bits, long-SOB selection, trace eviction, and increment semantics.
- Monitor payload low-address registers hold the low 32 bits of target addresses written when a monitor fires. Companion register families for high address, data, arm, config, and status are outside this chunk.
- Every visible register is 4-byte aligned. The generated names encode both the register family and array index, making the array stride explicit.

Important visible ranges:

- SOB subrange in chunk: indices 4692-8191, 3500 registers, address span `0x4104950` through `0x4107FFC`.
- MON_PAY_ADDRL subrange in chunk: indices 0-1084, 1085 registers, address span `0x4108000` through `0x41090F0`.
- Full arrays inferred from this file's generated pattern and adjacent lines: `SOB_OBJ_0..8191` and `MON_PAY_ADDRL_0..2047`.

The boundary at `0x4108000` is especially important because several callers treat `MON_PAY_ADDRL_0` as the exclusive end of the SOB object register window.

## Dependencies and Integration

Primary dependencies are generated-header relationships:

- `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h` includes this file, making the macros available to Gaudi2 driver implementation files.
- `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_masks.h` defines the bit masks for these register families.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_masks.h` extends mask usage with Gaudi2-specific SOB sign helpers.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2P.h` derives `NUM_OF_SOBS_IN_DCORE` from `SOB_OBJ_8191` and `SOB_OBJ_0`, and derives `SM_OBJS_BLOCK_SIZE` from broader sync-manager object boundaries.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c` uses the base constants in MMIO reads and writes, monitor setup, SOB reset/completion paths, reserved SOB handling, user mapping calculations, and address/payload programming.

The macros are part of a larger generated memory map. The correctness of this chunk depends on the generator preserving index order, stride, and family boundaries consistently across all chunks of the file.

## Risks and Edge Cases

- Off-by-one errors around `SOB_OBJ_8191` would break `NUM_OF_SOBS_IN_DCORE` and any resource accounting that assumes exactly 8192 SOB registers per DCORE.
- The `SOB_OBJ` to `MON_PAY_ADDRL` boundary is used as a size delimiter. Moving `MON_PAY_ADDRL_0` or introducing a gap would affect user mapping and debug dump ranges that calculate `MON_PAY_ADDRL_0 - SOB_OBJ_0`.
- Callers commonly compute addresses as `base + id * 4`. Any future register stride change would require changes in driver logic, not just regenerated macro names.
- The chunk contains only DCORE0 addresses. Gaudi2 code may add `DCORE_OFFSET` or use equivalent generated headers for other DCOREs; mismatching DCORE base arithmetic with DCORE0 constants can direct MMIO to the wrong block.
- The header is auto-generated and marked "DO NOT EDIT"; manual edits risk desynchronizing this file from hardware specs and companion mask headers.
- Because `MON_PAY_ADDRL` stores only the low 32 bits of a payload address, correct monitor programming depends on the adjacent `MON_PAY_ADDRH` family outside this chunk.

## Unresolved Cross-Chunk References

- Lines before 9406 define the file guard, hardware block comments, `SOB_OBJ_0..4691`, and the macro family start needed to document the whole SOB array from its base.
- Lines after 18575 continue `MON_PAY_ADDRL_1085..2047`, then define the remaining monitor register families: `MON_PAY_ADDRH`, `MON_PAY_DATA`, `MON_ARM`, `MON_CONFIG`, `MON_STATUS`, `SM_SEC`, and `SM_PRIV`.
- The final merged per-file report should reconcile this chunk's boundary observations with later chunks where `MON_PAY_ADDRH_0`, `MON_PAY_DATA_0`, `MON_ARM_0`, `MON_CONFIG_0`, `MON_STATUS_0`, and `SM_SEC_0` establish later block sizes and monitor programming layout.
- This chunk references semantics supplied by companion masks and Gaudi2 driver code, but those files are outside the source path being chunked; their details should be treated as integration context rather than content owned by this chunk.


### chunk_68c2ee7ab5d2_0003 lines 18576-27145

# Chunk Research: chunk_68c2ee7ab5d2_0003

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`
Line range: 18576-27145

## Scope and Purpose

This chunk is a generated Gaudi2 ASIC register-address header segment for `DCORE0_SYNC_MNGR_OBJS`, whose prototype is identified near the top of the file as `SOB_OBJS`. It contains only preprocessor `#define` constants and blank separator lines. There are no functions, structs, inline helpers, conditionals, or executable control flow in the chunk.

The range covers three monitor payload register arrays:

- The tail of `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_*`, from monitor index 1085 through 2047.
- The full `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRH_*` array, from monitor index 0 through 2047.
- The beginning of `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_*`, from monitor index 0 through 1273.

These macros expose MMIO offsets for per-monitor payload programming in DCORE0's sync manager. Driver code uses the `_0` symbols as array bases and computes per-monitor addresses with `mon_id * sizeof(u32)` or `mon_id * 4`, so the regular 4-byte stride is the key API contract represented by this generated block.

## APIs and Constants

The chunk defines 4,285 register constants:

- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_1085` through `_2047`: 963 constants, lines 18577-20501, addresses `0x41090F4` through `0x4109FFC`.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRH_0` through `_2047`: 2,048 constants, lines 20503-24597, addresses `0x410A000` through `0x410BFFC`.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_0` through `_1273`: 1,274 constants, lines 24599-27145, addresses `0x410C000` through `0x410D3E4`.

Each family is a dense 32-bit register array with one macro per monitor index and a 4-byte increment between adjacent indices:

- `MON_PAY_ADDRL_n = 0x4108000 + 4 * n`; this chunk begins at `n = 1085`.
- `MON_PAY_ADDRH_n = 0x410A000 + 4 * n`; this chunk contains the entire visible high-address array.
- `MON_PAY_DATA_n = 0x410C000 + 4 * n`; this chunk ends at `n = 1273`.

The matching mask header defines these fields as full-width 32-bit values:

- `DCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_ADDRL_MASK 0xFFFFFFFF`
- `DCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRH_ADDRH_MASK 0xFFFFFFFF`
- `DCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_DATA_MASK 0xFFFFFFFF`

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor makes these symbols available to compilation units that include the generated register header.

The effective runtime behavior appears in consumers such as `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c`, where code programs monitor payloads by writing:

- low 32 bits of a target address to `MON_PAY_ADDRL_0 + mon_offset`,
- high 32 bits of that target address to `MON_PAY_ADDRH_0 + mon_offset`,
- payload data to `MON_PAY_DATA_0 + mon_offset`.

Those consumers assume `mon_offset` is `monitor_id * 4` and that the same monitor index selects corresponding low-address, high-address, and data registers.

## State and Data Model

This chunk contributes compile-time symbolic state only. It does not allocate storage or mutate driver state.

The represented hardware state is per-monitor payload configuration:

- `MON_PAY_ADDRL_n` stores the low 32 bits of the address written when monitor `n` fires.
- `MON_PAY_ADDRH_n` stores the high 32 bits of that address.
- `MON_PAY_DATA_n` stores the 32-bit payload written to the configured address.

The arrays are laid out as contiguous MMIO windows:

- `ADDRL`: `0x4108000-0x4109FFC` for 2048 entries, with this chunk covering only the second half.
- `ADDRH`: `0x410A000-0x410BFFC` for 2048 entries, fully covered here.
- `DATA`: starts at `0x410C000`, with this chunk covering entries 0-1273 and the next chunk expected to continue the remaining entries.

## Dependencies

The direct dependency is the surrounding generated header structure: include guards, SPDX/license text, and the `DCORE0_SYNC_MNGR_OBJS` register block declaration are outside this line range but required for normal inclusion.

Functional dependencies are external to this chunk:

- Gaudi2 driver code uses these macros through MMIO helpers such as `WREG32`.
- Address programming uses Linux helpers/macros such as `lower_32_bits`, `upper_32_bits`, and `CFG_BASE` in consumer code.
- Field meanings for related sync-manager registers come from `dcore0_sync_mngr_objs_masks.h`.
- The macro values must match the hardware register map generated for Gaudi2 DCORE0 sync-manager objects.

## Risks and Edge Cases

The primary risk is generated-map drift. If any address, index, or stride is changed manually, driver code that computes `base + mon_id * 4` can silently program the wrong monitor register.

The line range starts at a blank line immediately before `MON_PAY_ADDRL_1085`, so the `ADDRL` array begins in an earlier chunk. A reviewer looking only at this chunk cannot see `MON_PAY_ADDRL_0`, even though consumer code depends on that base symbol.

The line range ends at `MON_PAY_DATA_1273`, while the following line defines `MON_PAY_DATA_1274`. This means the `DATA` array is split across chunk boundaries. Any count or maximum-index conclusion about `MON_PAY_DATA` must be confirmed in the next chunk.

The `ADDRH` array is complete in this chunk and spans 2048 entries, matching the likely monitor count implied by the `ADDRL` tail ending at index 2047. The partial `DATA` coverage should not be interpreted as a shorter hardware array.

Because all field masks are full-width 32-bit masks, the header itself does not enforce address alignment, valid monitor IDs, or payload semantics. Bounds checking and monitor allocation correctness must come from driver logic outside this generated register map.

## Unresolved Cross-Chunk References

- `MON_PAY_ADDRL_0` through `MON_PAY_ADDRL_1084` are defined before this chunk and provide the base and first part of the low-address payload array.
- `MON_PAY_DATA_1274` and later entries continue after this chunk. The final `DATA` array size and last address are unresolved from this range alone.
- Related monitor configuration and arm registers, including `MON_CONFIG_*` and `MON_ARM_*`, are outside this chunk but are programmed together with payload address/data registers by Gaudi2 monitor setup code.
- The final per-file report should reconcile this chunk with adjacent chunks so the complete `MON_PAY_ADDRL`, `MON_PAY_ADDRH`, and `MON_PAY_DATA` register windows are documented consistently.


### chunk_683ebeac0149_0004 lines 27146-36263

# Chunk Research: chunk_683ebeac0149_0004

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`
Line range: 27146-36263

## Scope and Role

This chunk is part of an auto-generated Gaudi2 ASIC register header for the DCORE0 sync-manager object block (`DCORE0_SYNC_MNGR_OBJS`, prototype `SOB_OBJS`). The visible range contains only preprocessor register-address definitions: 4,559 `#define` entries and blank separator lines. There are no C functions, structs, enums, inline helpers, conditionals, or executable statements in this chunk.

The chunk covers monitor-object register arrays used by the sync manager. It starts in the middle of the `MON_PAY_DATA` array, contains the complete `MON_ARM` array, and ends in the middle of the `MON_CONFIG` array.

## Visible Register API Surface

- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_1274` through `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_2047`, lines 27147-28693, map 774 monitor payload-data registers from `0x410D3E8` through `0x410DFFC`.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_ARM_0` through `mmDCORE0_SYNC_MNGR_OBJS_MON_ARM_2047`, lines 28695-32789, map all 2,048 monitor arm registers from `0x410E000` through `0x410FFFC`.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_0` through `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_1736`, lines 32791-36263, map the first 1,737 monitor configuration registers from `0x4110000` through `0x4111B20`.
- Every visible register advances by 4 bytes from the previous index in the same family, matching the 32-bit MMIO stride expected by call sites that compute `base + index * sizeof(u32)` or `base + mon_offset`.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants used by Gaudi2 driver code to form MMIO register addresses.

The effective control flow is in consumers outside this chunk: driver routines select a monitor id, compute a byte offset, write payload/address/configuration registers, and finally write `MON_ARM` to arm the monitor. Repository references show these macros used with `WREG32`, `FIELD_PREP`, `lower_32_bits`, and `upper_32_bits` in Gaudi2 sync-manager setup paths. This chunk itself only provides the address constants those paths rely on.

## State Model

- The hardware state represented here is an indexed monitor-object table for DCORE0.
- `MON_PAY_DATA_n` holds the payload value written when monitor `n` fires. Its bit layout is described by masks such as `DCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_DATA_MASK` in the sibling mask header.
- `MON_ARM_n` holds the arm/trigger definition for monitor `n`. The sibling mask header defines fields for `SID`, `MASK`, `SOP`, and `SOD`, which consumers combine with `FIELD_PREP`.
- `MON_CONFIG_n` holds per-monitor configuration bits. The sibling mask header defines fields including `LONG_SOB`, `CQ_EN`, `WR_NUM`, `LBW_EN`, `MSB_SID`, and `LONG_HIGH_GROUP`.
- The macro numbering implies a one-to-one relation between monitor index and same-index entries across `MON_PAY_ADDRL`, `MON_PAY_ADDRH`, `MON_PAY_DATA`, `MON_ARM`, `MON_CONFIG`, and later monitor status/security regions elsewhere in the file.

## Dependencies

- The file is guarded by `ASIC_REG_DCORE0_SYNC_MNGR_OBJS_REGS_H_` and is included indirectly through `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h`.
- Field interpretation depends on `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_masks.h`; this chunk gives addresses only, not bit positions or masks.
- Runtime access depends on the Habanalabs register I/O layer and MMIO helpers such as `WREG32`/`RREG32`, plus Linux bitfield helpers like `FIELD_PREP`/`FIELD_GET`.
- Cross-DCORE addressing depends on architectural constants such as `DCORE_OFFSET` and `CFG_BASE` in Gaudi2 driver code. These constants are not declared in this chunk, but consumers use them with DCORE0 base macros to address equivalent blocks on other DCOREs.
- Security/protection setup in Gaudi2 code uses contiguous monitor ranges. The fixed 4-byte stride and complete 2,048-entry array shape are part of that contract.

## Risks and Invariants

- This is an auto-generated register map; manual edits would risk diverging from the ASIC specification. The file prologue explicitly marks the generated region as not for editing.
- Consumers often compute addresses from `_0` plus `mon_id * 4` instead of naming every macro. Any break in contiguity, stride, or ordering would silently target the wrong hardware register.
- The chunk boundaries split register families. `MON_PAY_DATA_0` through `MON_PAY_DATA_1273` are outside this chunk, and `MON_CONFIG_1737` through `MON_CONFIG_2047` continue after it. A per-file report must merge these chunks before making whole-array claims.
- The visible `MON_CONFIG` slice is incomplete. Code that assumes all 2,048 monitor config definitions are visible from this report alone would undercount the hardware monitors by 311 entries.
- Bitfield semantics are not encoded in these macros. Using a `MON_ARM` mask with a `MON_CONFIG` address, or using a payload value as an arm value, will compile because all macros are plain integer constants.
- Register addresses are DCORE0-relative MMIO offsets. Callers that need another DCORE must add the correct DCORE offset; using DCORE0 addresses directly would configure only DCORE0.
- Monitor programming order matters in consumers even though this chunk cannot express it. Payload address/data and configuration should be set before arming a monitor; writing `MON_ARM_n` early can expose partially programmed monitor state.

## Unresolved Cross-Chunk References

- The preceding chunk contains earlier monitor payload data definitions, including `MON_PAY_DATA_0` through `MON_PAY_DATA_1273`, and likely other related monitor payload address arrays.
- The next chunk contains the rest of the `MON_CONFIG` array starting at `MON_CONFIG_1737`, followed by later sync-manager object registers.
- Whole-file array counts for monitor payload, arm, config, status, security, and SOB object registers must be validated by adjacent chunk reports because this chunk starts and ends inside generated arrays.
- The actual monitor programming flows are in Gaudi2 driver source files, especially code using `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_0`, `mmDCORE0_SYNC_MNGR_OBJS_MON_ARM_0`, and `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_0`; this chunk only exposes their expanded address ranges.


### chunk_472cc99581fc_0005 lines 36264-43543

# Chunk Research: chunk_472cc99581fc_0005

Source: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`  
Line range: 36264-43543

## Scope

This chunk is the final slice of the auto-generated Gaudi2 `DCORE0_SYNC_MNGR_OBJS` register-address header. The file identifies the block as prototype `SOB_OBJS`; this range contains only preprocessor address macros and the closing header guard.

The visible register families are:

- `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_1737` through `_2047`, addresses `0x4111B24` through `0x4111FFC`, 311 registers.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_STATUS_0` through `_2047`, addresses `0x4112000` through `0x4113FFC`, 2048 registers.
- `mmDCORE0_SYNC_MNGR_OBJS_SM_SEC_0` through `_639`, addresses `0x4114000` through `0x41149FC`, 640 registers.
- `mmDCORE0_SYNC_MNGR_OBJS_SM_PRIV_0` through `_639`, addresses `0x4115000` through `0x41159FC`, 640 registers.

Every macro in the register arrays advances by one 32-bit word (`+0x4`). The chunk starts in the middle of the `MON_CONFIG` array and ends at the file's `#endif`.

## APIs And Data Shape

The public API exposed by this chunk is a generated set of C preprocessor constants for MMIO register offsets. Driver code includes this header and uses these constants with register access helpers such as `WREG32`, `RREG32`, `gaudi2_memset_device_lbw`, and offset arithmetic.

The macro naming convention encodes the hardware block and indexed register:

- `MON_CONFIG_N` configures monitor `N`. Its bit layout is defined in `dcore0_sync_mngr_objs_masks.h` with fields including `LONG_SOB`, `CQ_EN`, `WR_NUM`, `LBW_EN`, `MSB_SID`, and `LONG_HIGH_GROUP`.
- `MON_STATUS_N` exposes monitor status for monitor `N`. The mask header defines `VALID`, `PENDING`, `PROT`, and `PRIV` fields.
- `SM_SEC_N` exposes security vectors for sync-manager object regions.
- `SM_PRIV_N` exposes privilege vectors for sync-manager object regions.

The address map is contiguous across the families visible here: the last config address `0x4111FFC` is followed by status base `0x4112000`; the status region ends at `0x4113FFC`, followed by `SM_SEC_0` at `0x4114000`; `SM_SEC_639` at `0x41149FC` is followed by an address gap before `SM_PRIV_0` at `0x4115000`.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior comes from code that interprets these constants as MMIO offsets.

Important visible control-flow implications in consumers:

- Monitor initialization code computes `offset = first_available_user_mon[0] * 4`, then uses `mmDCORE0_SYNC_MNGR_OBJS_MON_STATUS_0 + offset` and `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_0 + offset` as bases for bulk initialization.
- The size of the monitor region is computed using `mmDCORE0_SYNC_MNGR_OBJS_SM_SEC_0 - mmDCORE0_SYNC_MNGR_OBJS_MON_STATUS_0`, so the transition from `MON_STATUS` to `SM_SEC` in this chunk is part of a runtime range boundary.
- `gaudi2P.h` derives `DCORE_NUM_OF_MONITORS` from `mmDCORE0_SYNC_MNGR_OBJS_MON_STATUS_2047` and `_0`; this chunk contains both endpoints and therefore establishes the monitor count as 2048.

## State And Invariants

The state represented here is immutable generated hardware metadata. There are no variables, functions, or local mutable state.

Key invariants:

- All indexed macros are 32-bit register offsets with a fixed 4-byte stride.
- `MON_STATUS` is a full 2048-entry array, matching monitor indexing used elsewhere in the driver.
- `SM_SEC` and `SM_PRIV` are full 640-entry arrays.
- `MON_CONFIG` is only partially present in this chunk; indexes `0` through `1736` are defined in earlier lines.
- The include guard closes at line 43543, so any later append to this header would be outside the guard unless the generated file structure changes.

## Dependencies

Direct dependencies and consumers visible from repository references:

- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c` uses monitor config/status offsets for monitor programming, user monitor initialization, and LBW memset operations.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2P.h` computes `DCORE_NUM_OF_MONITORS` from the status macro endpoints and uses `SM_OBJS_BLOCK_SIZE` from the broader sync-manager object map.
- `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_masks.h` provides the field masks for the register families in this chunk.
- Other DCORE register headers likely mirror this address layout with a DCORE offset; driver loops add `DCORE_OFFSET` to program equivalent blocks on other dcores.

## Risks

The main maintenance risk is accidental drift in generated offsets. A single incorrect value can redirect a register access to a different monitor, to a security/privilege vector, or into a reserved gap.

The monitor region boundaries are especially sensitive. Driver code bulk-writes from `MON_STATUS_0` to `SM_SEC_0` and from `MON_CONFIG_0` using a size derived from the same boundary. If the contiguous address assumptions are broken, initialization can under-clear active monitors or overwrite unrelated sync-manager state.

The `SM_SEC` and `SM_PRIV` arrays are security-sensitive by name and mask layout. Mis-indexing or stale generated values could expose or deny access to sync-manager objects in ways that are difficult to diagnose from higher-level code.

Because this is marked auto-generated, manual edits are likely to be overwritten or become inconsistent with sibling generated mask/register headers. Correct fixes should go through the generator or upstream register database.

## Unresolved Cross-Chunk References

The chunk begins inside the `MON_CONFIG` array. The base macro `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_0`, indexes `0..1736`, and the earlier monitor payload/arm register families are outside this chunk but are required to understand full monitor programming.

Field semantics are not defined in this file; they come from `dcore0_sync_mngr_objs_masks.h` and from hardware documentation for the `SOB_OBJS` prototype.

This chunk is for DCORE0 only. Driver loops that add `DCORE_OFFSET` depend on equivalent layouts for other dcores, but those sibling generated headers are outside this chunk.

