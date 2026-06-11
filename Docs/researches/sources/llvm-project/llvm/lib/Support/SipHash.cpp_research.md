# Research: sources/llvm-project/llvm/lib/Support/SipHash.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/SipHash.cpp`
- Provides ABI-stable SipHash wrappers: `getSipHash_2_4_64`, `getSipHash_2_4_128`, `getStableSipHash`, and `getPointerAuthStableSipHash`.
- Depends on bundled `siphash/SipHash.h`, endian helpers, and `StringExtras`; the stable 64-bit hash uses a fixed 16-byte key and decodes the result as little-endian.
- Risks/study notes: stability is the point here, so changing the key, round counts, or byte-order convention would be ABI-significant; pointer-auth discriminator logic intentionally forces a non-zero 16-bit result.
