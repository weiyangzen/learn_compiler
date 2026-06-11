# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ptrauth-debuginfo.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ptrauth-debuginfo.c`
Purpose: verifies pointer-authenticated types are represented with `DW_TAG_LLVM_ptrauth_type` and correct attributes for globals and `__block` locals. Important symbols are `g1`, `ptr`, and fields like `ptrAuthKey`, `ptrAuthIsAddressDiscriminated`, `ptrAuthExtraDiscriminator`. Integration is ptrauth type lowering into debug metadata on Apple and AArch64 Linux; risk is metadata schema evolution.
