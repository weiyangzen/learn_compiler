# Research: sources/llvm-project/llvm/include/llvm/Support/Endian.h

Source group: `group-006233-90609669b769`
Grouped report: `Docs/researches/groups/group-006233-90609669b769_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Endian.h`
- Purpose: low-level endian-aware memory IO for binary parsers/emitters. `endian::read`/`write` use `memcpy` plus `byte_swap`, so callers can load/store typed values without type-punning UB.
- Important symbols: `aligned`/`unaligned`, `detail::PickAlignment`, `readNext`/`writeNext`, `readAtBitAlignment`/`writeAtBitAlignment`, and `packed_endian_specific_integral` with many aliases like `ulittle32_t`, `big64_t`, `aligned_big_t<T>`, plus convenience `read16le`/`write32be`.
- Dependencies/integration: relies on `llvm::endianness` from `ADT/bit.h`, `sys::swapByteOrder`, `LLVM_ASSUME_ALIGNED`, and `std::make_unsigned_t`; this is a core building block for on-disk formats and wire encodings across LLVM.
- Risks/study notes: bit-aligned helpers require `startBit < 8` and readable/writable space for `2 * sizeof(value_type)` bytes; alignment assertions are caller promises; signed shifts are carefully masked but still worth auditing when extending to odd-width/custom integer types.
