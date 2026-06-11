# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse2_x86-64_windows_msvc.asm

Source group: `group-006384-eaaacf607edc`
Grouped report: `Docs/researches/groups/group-006384-eaaacf607edc_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse2_x86-64_windows_msvc.asm`
Purpose: MASM/MSVC assembly variant of the same Windows SSE2 backend. It provides `llvm_blake3_hash_many_sse2`, `llvm_blake3_compress_in_place_sse2`, and `llvm_blake3_compress_xof_sse2`, plus underscore aliases.

Important symbols/configuration:
- Public entry points mirror the GNU file semantically.
- Labels like `outerloop4`, `innerloop4`, `final3blocks`, `innerloop2`, `innerloop1` make the 4-way, 2-way, and 1-way structure more explicit than the GNU syntax file.
- Constant tables in `_RDATA` match the GNU variant: IV vectors, counter-add vectors, carry mask, and pseudo-blend masks.

Dependencies:
- MASM syntax and PE/COFF section conventions (`_TEXT`, `_RDATA`).
- Same Windows x64 ABI assumptions as the GNU version.
- Uses only SSE2-era instructions; pseudo-blending is done via `pand`/`por` with masks.

Integration role:
- Functionally the same optimized backend as the GNU file, but for MSVC/MASM-based builds.
- Likely exists to avoid assembler portability problems while keeping one algorithmic implementation per platform/toolchain family.

Risks:
- This file duplicates almost all logic from the GNU Windows assembly file; divergence between the two is a maintenance hazard.
- Constant definitions must stay bit-identical across variants.
- ABI bugs here would be toolchain-specific and hard to catch if only one Windows assembler path is routinely tested.

Study notes:
- The naming is clearer than the GNU file: `outerloop4` hashes four inputs, `final3blocks` handles leftovers.
- The code structure is a near textual port of the GNU assembly, useful for cross-checking semantics.
- `CMP_MSB_MASK` is declared as `dd 8 dup(80000000H)` here, reflecting MASM formatting rather than a conceptual difference.
