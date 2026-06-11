# Research: sources/llvm-project/llvm/include/llvm/Support/SipHash.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/SipHash.h`
- Purpose: exposes SipHash-2-4 helpers plus two stable wrapper hashes used for ABI-sensitive string hashing and pointer-auth discriminators.
- Key symbols: `getSipHash_2_4_64`, `getSipHash_2_4_128`, `getStableSipHash`, `getPointerAuthStableSipHash`.
- Dependencies/integration/risk: depends on `ArrayRef<uint8_t>` and `StringRef`; comments state the stable wrappers use a fixed seed and endian interpretation. Risk: “stable” here means algorithmically fixed for ABI purposes, so changing implementation details would be externally visible.
