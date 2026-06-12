# Research: sources/linux/sound/pci/nm256/nm256_coef.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b05d0ef7be3b_0001: lines 1-3915
- chunk_ba2e398f9c5c_0002: lines 3916-4608

## Synthesized Findings

### chunk_b05d0ef7be3b_0001 lines 1-3915

# Chunk Research: chunk_b05d0ef7be3b_0001

Source path: `sources/linux/sound/pci/nm256/nm256_coef.c`
Line range: 1-3915

## Scope

This chunk is the first and dominant portion of the NM256 audio coefficient table. It defines the coefficient table size macro and begins the `coefficients` byte array, then continues raw coefficient initializer data through line 3915. The requested range ends in the middle of the initializer; the closing brace and the companion `coefficient_sizes` table are outside this chunk.

The file is not compiled as a standalone translation unit in the local driver. `sources/linux/sound/pci/nm256/nm256.c` includes it directly with `#include "nm256_coef.c"` after the `struct nm256` definitions and before the coefficient loader functions.

## APIs And Data

- `NM_TOTAL_COEFF_COUNT` is defined as `0x3158` at line 2. In the including driver this represents the total coefficient count used to size the aggregate byte table as `NM_TOTAL_COEFF_COUNT * 4`, which is `50528` bytes.
- `coefficients` is declared at line 4 as `static const char coefficients[NM_TOTAL_COEFF_COUNT * 4]`. It has internal linkage in the including translation unit and is intended as immutable driver-owned coefficient data.
- Lines 5-3915 contain only numeric byte initializers such as `0xFF`, `0x2F`, and `0x00`. Within this chunk there are no functions, structs, typedefs, register definitions, conditionals, loops, or exported symbols.
- The visible payload appears to be ordered as raw byte data. Many adjacent byte pairs look like little-endian signed or fixed-point coefficient words, but this chunk does not document the semantic grouping; consumers treat the array as bytes and copy ranges into NM256 device memory.
- The chunk contains 43,021 visible byte literals from the `coefficients` initializer. This is only a prefix of the declared 50,528-byte array because the initializer continues after line 3915.

## Control Flow

There is no executable control flow in this chunk. The only runtime effect comes from external code reading slices of `coefficients`.

The relevant consumer flow is in `nm256.c`: `snd_nm256_set_format()` maps a PCM runtime sample rate to an index using the eight supported rates `8000, 11025, 16000, 22050, 24000, 32000, 44100, 48000`, then calls `snd_nm256_load_coefficient()`. That loader uses `coefficient_sizes[]` to compute the starting offset with `snd_nm256_get_start_offset()`. It either copies one coefficient slice from `coefficients + offset` into a per-stream coefficient buffer, or copies the entire `coefficients` table to a cached device buffer and points hardware registers at the selected slice.

Playback uses coefficient entries `0-7`; capture uses entries `8-15`. The capture index mapping and the actual sizes for those entries are not in this chunk because `coefficient_sizes[]` starts after the array close near the end of the file.

## State And Data Effects

- This chunk contributes read-only static storage to the `snd-nm256` driver object because it is included by `nm256.c`.
- It does not mutate driver state by itself. The external loader mutates `struct nm256` fields such as `coeffs_current`, `all_coeff_buf`, and `coeff_buf[]` only when copying or referencing this table.
- It contributes directly to device memory layout decisions in `nm256.c`: when coefficient caching is enabled, `chip->buffer_size` is increased by `NM_TOTAL_COEFF_COUNT * 4`; without caching, separate maximum playback and record coefficient buffers are reserved.
- The array contents are hardware-facing data. Any byte change can alter sample-rate conversion/filter behavior for playback or capture even though no C control flow changes.

## Dependencies

- The chunk depends on being included in `nm256.c` or another translation unit that can accept the later `u16 coefficient_sizes[]` declaration outside this range. In current usage, `nm256.c` supplies the kernel type environment and the consumer functions.
- Runtime use depends on `snd_nm256_write_buffer()` for copying bytes into mapped device memory and `snd_nm256_writel()` for programming the coefficient start/end registers.
- Correct indexing depends on the out-of-range `coefficient_sizes[16]` table. `snd_nm256_get_start_offset()` sums those sizes and uses the result as a byte offset into `coefficients`.
- Correct total-copy behavior depends on `NM_TOTAL_COEFF_COUNT` matching the complete initializer across this chunk and the continuation chunk.
- The data is tied to NM256 hardware register conventions visible in `nm256.c`, especially `NM_COEFF_START_OFFSET`, `NM_COEFF_END_OFFSET`, playback/capture register offsets, and the playback-specific end-address decrement.

## Risks And Invariants

- The range ends mid-initializer at line 3915. Any analysis of array completeness, final syntax, or `coefficient_sizes[]` consistency requires the continuation lines after 3915.
- `NM_TOTAL_COEFF_COUNT * 4` must remain consistent with the total byte count in the full initializer. If the total size is changed without updating buffer reservation and cached-copy logic, the driver can under-copy, over-copy, or program invalid hardware coefficient pointers.
- `coefficient_sizes[]` must describe byte ranges that stay within the full `coefficients` array. The loader does not visibly bounds-check the computed offset and size before copying or programming device addresses.
- The table is declared as `char`, while many literals are greater than `0x7f`. Current code treats the object as raw bytes, but any future code that interprets elements as signed numeric `char` values would be fragile.
- Because the file is included as source, `static` internal linkage avoids global symbol conflicts only as long as it is included once in a translation unit. Including it from multiple places would duplicate the large table in each object.
- The comments in `nm256.c` call the coefficient handlers "magic", so the provenance and hardware meaning of the byte values are opaque in-tree. Regenerating or editing individual values without a known coefficient-generation process is high risk.

## Unresolved Cross-Chunk References

- The `coefficients` initializer continues after line 3915 and closes at line 4599; this chunk cannot verify the complete byte payload alone.
- `coefficient_sizes[8 * 2]` is declared after the initializer, outside this range. It is required to split the byte table into eight playback and eight capture coefficient entries.
- The sample-rate table, coefficient loader functions, cache mode, and hardware register writes are in `sources/linux/sound/pci/nm256/nm256.c`, not in this source range.
- The exact hardware interpretation of each coefficient block is not visible here. The chunk exposes only raw table bytes and the total declared size.


### chunk_ba2e398f9c5c_0002 lines 3916-4608

# Chunk Research: chunk_ba2e398f9c5c_0002

Source: `sources/linux/sound/pci/nm256/nm256_coef.c`, lines 3916-4608.

## Scope

This chunk covers the tail of `static const char coefficients[NM_TOTAL_COEFF_COUNT * 4]` and the full declaration of `static const u16 coefficient_sizes[8 * 2]`.

The coefficient array is declared near the top of the file with `NM_TOTAL_COEFF_COUNT` set to `0x3158`, so the expected coefficient payload is `0x3158 * 4 == 50528` bytes. Lines 3916-4599 contain the final 7507 byte literals of that payload, starting after 43021 earlier coefficient bytes and ending at the array terminator. Lines 4601-4607 then define the 16-entry size table used to partition the byte blob into playback and capture coefficient entries.

## APIs And Data Contracts

- `coefficients` is a file-local `static const char` byte array. It is not an API by itself, but because `nm256.c` directly includes `nm256_coef.c`, the array is visible to the coefficient loader functions in that translation unit.
- The byte literals are stored as raw `char` values, not `u8`. Many literals are greater than `0x7f`; users copy them as bytes with `snd_nm256_write_buffer()`, so signedness should not matter as long as the data is treated byte-wise.
- `coefficient_sizes[8 * 2]` is the explicit index table for slicing `coefficients`. The first 8 entries are playback sizes, and the second 8 are capture sizes.
- The size table values are:
  - Playback: `0x00C0`, `0x5000`, `0x0060`, `0x2800`, `0x0040`, `0x0060`, `0x1400`, `0x0000`.
  - Capture: `0x0020`, `0x1260`, `0x0020`, `0x1260`, `0x0000`, `0x0040`, `0x1260`, `0x0000`.
- These sizes sum to 50528 bytes, matching `NM_TOTAL_COEFF_COUNT * 4`.

## Logical Coefficient Coverage

Using the size table declared at the end of this chunk, the line range covers byte offsets 43021-50527 of `coefficients`.

- It begins in coefficient entry 11, which is capture table entry 3. That entry spans offsets 41056-45759, so this chunk only contains its final 2739 bytes.
- It then contains zero-sized coefficient entry 12 implicitly at offset 45760.
- It contains coefficient entry 13, capture table entry 5, spanning offsets 45760-45823.
- It contains coefficient entry 14, capture table entry 6, spanning offsets 45824-50527.
- It ends immediately before zero-sized coefficient entry 15, whose logical start is offset 50528.

The first byte in this chunk is therefore not a standalone semantic boundary. It is a continuation of a coefficient entry that started in an earlier chunk.

## Control Flow

There is no executable control flow inside this chunk. Runtime control flow is imposed by consumers in `nm256.c`:

- `snd_nm256_get_start_offset(which)` walks `coefficient_sizes` and sums earlier entries to compute the byte offset into `coefficients`.
- `snd_nm256_load_one_coefficient()` copies `coefficient_sizes[which]` bytes from `coefficients + offset` into the chip coefficient buffer, then writes start and end addresses to the hardware coefficient registers.
- `snd_nm256_load_coefficient()` maps a PCM rate index to a playback coefficient entry `0-7` or capture coefficient entry `8-15`; capture indexes are selected by adding 8.
- `snd_nm256_set_format()` chooses the coefficient index from the fixed sample-rate list `8000, 11025, 16000, 22050, 24000, 32000, 44100, 48000`.

For this chunk specifically, the relevant runtime entries are capture indexes 11, 13, and 14. Index 12 is valid but has size zero.

## State And Dependencies

- The data depends on `NM_TOTAL_COEFF_COUNT` matching the literal count in the initializer. This chunk completes that invariant.
- The table depends on the consumer convention that playback entries precede capture entries and that each stream has exactly 8 rate slots.
- The zero-sized entries rely on consumers tolerating size `0`. `snd_nm256_load_one_coefficient()` still writes coefficient register pointers even for a zero-sized entry, and for playback it decrements `size`; this chunk's zero-sized entries are capture-side, but the general behavior is a cross-file risk.
- The data is loaded either through per-stream coefficient buffers (`chip->coeff_buf`) or through a cached full coefficient buffer (`chip->all_coeff_buf`) depending on `chip->use_cache`.
- Hardware-facing dependencies include `NM_COEFF_START_OFFSET`, stream register offsets, and `snd_nm256_write_buffer()` / `snd_nm256_writel()` in `nm256.c`.

## Risks

- A single byte insertion, deletion, or typo in the coefficient literals can shift every later coefficient boundary. Since this chunk contains the final bytes and the size table, count drift would likely break capture coefficients for multiple rates.
- The chunk starts mid-entry and likely mid-pair with the previous line range, so reviewing it in isolation cannot validate local numeric alignment of 16-bit DSP coefficients.
- `coefficients` is typed as `char`; although current use copies raw bytes, any future arithmetic or comparison on these values could be affected by implementation-defined signedness.
- The size table is the only structure describing the blob. There are no per-entry named constants, checksums, or compile-time assertions tying `ARRAY_SIZE(coefficients)` to the sum of `coefficient_sizes`.
- Zero-sized coefficient entries may be intentional unsupported-rate placeholders, but the loader does not document their semantic meaning. If a zero-sized capture entry is selected, hardware register programming behavior depends on the broader driver and device expectations.

## Unresolved Cross-Chunk References

- The beginning of coefficient entry 11 is in an earlier chunk, so the complete bytes for capture rate slot 3 must be validated across the 41056-45759 byte range.
- The declaration of `coefficients` and most of its initializer are outside this chunk; only whole-file counting confirms that this tail completes the expected 50528 bytes.
- The hardware meaning of the coefficient values is not derivable from this chunk. The comments in `nm256.c` label the coefficient handlers as magic, suggesting the values are vendor/device-specific filter or DSP programming data.
- The runtime behavior for zero-sized entries should be reviewed with the loader code and any surrounding rate constraints before assuming those entries are unreachable.

