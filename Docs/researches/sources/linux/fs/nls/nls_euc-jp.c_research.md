# Research: sources/linux/fs/nls/nls_euc-jp.c

## Purpose
This file registers the `euc-jp` NLS table and implements EUC-JP conversion by translating between EUC-JP byte sequences and the existing `cp932` Shift-JIS table. It covers ASCII/JIS X 0201 romaji, half-width kana via SS2, JIS X 0208, user-defined character ranges, and IBM/NEC extension compatibility mappings.

## Important APIs/Data Structures
The module exposes an `nls_table` named `euc-jp` with `uni2char` and `char2uni`. `p_nls` stores the loaded `cp932` table, and its case maps are reused. Conversion helpers include `MAP_SJIS2EUC`, `MAP_EUC2SJIS`, `sjisibm2euc`, `euc2sjisibm_jisx0212`, `euc2sjisibm_g3upper`, `euc2sjisibm`, and `sjisnec2sjisibm`. Large static tables map IBM extended SJIS code points to EUC G3/JIS X 0212 forms and back.

## Control Flow
`init_nls_euc_jp` loads `cp932`, copies its upper/lower maps, then registers the EUC-JP table. `uni2char` first asks `cp932` to encode Unicode into SJIS bytes, then rewrites the result into EUC-JP according to byte class: SS2 kana, two-byte JIS X 0208, UDC low/high ranges, IBM extensions, or NEC/IBM remapping. `char2uni` performs the reverse: classify EUC input, build a temporary SJIS byte sequence, and delegate Unicode decoding to `cp932`. Module exit unregisters the table and unloads `cp932`.

## Dependencies
This file depends on `linux/nls.h`, module registration, errno values, `ARRAY_SIZE`, and the availability of `cp932` through `load_nls("cp932")`. It relies on NLS callback conventions where return values are consumed byte counts or negative errors.

## Integration Points
Filesystems using `load_nls("euc-jp")` receive this table through the common NLS registry. It integrates tightly with the `cp932` NLS module because all Unicode knowledge is delegated there after EUC/SJIS byte reshaping. It also inherits `cp932` case folding tables.

## Risks
The IBM extension tables and offset formulas are sensitive to off-by-one and range-classification mistakes. Some EUC G3/JIS X 0212 characters intentionally return `-EINVAL`, so callers must tolerate unmappable input. Bound-length handling varies between malformed/truncated sequences and output expansion to SS2/SS3, making buffer-size tests important. Registration fails if `cp932` is unavailable.

## Test/Build Signals
Build coverage should compile this file as the `euc-jp` NLS module and ensure `cp932` is available. Runtime signals include successful `load_nls("euc-jp")`, round-trip tests for ASCII, kana, JIS X 0208, UDC, and IBM extensions, plus negative tests for truncated SS2/SS3 sequences and insufficient output buffers.
