# Research: sources/linux/lib/zstd/common/entropy_common.c

## Purpose
`entropy_common.c` implements shared FSE and HUF entropy metadata parsing and error/version wrappers used by Zstd compression and decompression.

## Important APIs/Data Structures
- Version/error wrappers: `FSE_versionNumber()`, `FSE_isError()`, `FSE_getErrorName()`, `HUF_isError()`, and `HUF_getErrorName()`.
- FSE normalized-count readers: `FSE_readNCount()`, `FSE_readNCount_bmi2()`, and internal body variants.
- HUF statistics readers: `HUF_readStats()`, `HUF_readStats_wksp()`, and internal body variants.
- Uses normalized counter arrays, Huffman weight arrays, rank statistics, table log outputs, and caller-provided workspaces.

## Control Flow
`FSE_readNCount_body()` decodes the compact normalized-count header by reading table log, iterating symbols, handling zero-repeat runs, updating remaining probability mass, and returning consumed bytes or an error. It has a small-buffer fallback that copies up to eight bytes into a local buffer. `HUF_readStats_body()` reads either a direct nibble-packed weight header or an FSE-compressed header, builds rank stats, infers the final symbol weight from the remaining power-of-two mass, validates tree construction constraints, and returns consumed bytes.

## Dependencies
The file includes `mem.h`, `error_private.h`, `fse.h`, `huf.h`, and `bits.h`. BMI2-specialized variants are compiled behind `DYNAMIC_BMI2` and use `BMI2_TARGET_ATTRIBUTE` from compiler support.

## Integration Points
FSE decompression table construction and HUF table readers use these parsed normalized counts/weights. The public-ish FSE/HUF error wrappers route through the private Zstd error system. `zstd/Makefile` includes this in `zstd_common-y`.

## Risks
Header parsing is security-sensitive because it consumes compressed input. Bounds checks on `hbSize`, `srcSize`, symbol counts, repeat runs, table logs, workspace size, and weight totals must remain correct. BMI2 and default variants must produce identical results.

## Test/Build Signals
Tests should cover valid FSE NCount headers, small headers, too-large table logs, remaining-mass corruption, max symbol too small, direct HUF headers, FSE-compressed HUF headers, invalid weights, and BMI2/non-BMI2 equivalence.
