# Research: sources/llvm-project/clang/test/Index/pch-with-errors.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/pch-with-errors.c`
Purpose: verify that indexing/parsing can still work with a PCH built from erroneous code when explicitly allowed, and that normal clang rejects such PCHs unless `-fallow-pch-with-compiler-errors` is used. The header half intentionally contains many errors and incomplete constructs.

Important symbols/configuration: bad include `"blahblah.h"`, conflicting `erroneous` declarations, incomplete types used as fields/params, malformed `struct S`, split `#ifndef HEADER`, `c-index-test -write-pch`, `-index-file`, and clang-side failure checks. Dependencies are error-tolerant PCH handling, indexing under invalid ASTs, and `-detailed-preprocessing-record`. Risk is that any parser recovery change may alter whether downstream `foo`/`erroneous` references remain indexable.

Study notes: the file distinguishes three behaviors: tolerant libclang parse/index, hard clang rejection of erroneous PCH, and graceful error on nonexistent source input.
