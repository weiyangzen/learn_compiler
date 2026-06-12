# Research: sources/linux/tools/perf/arch/x86/tests/insn-x86-dat-64.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c90e6e0216e8_0001: lines 1-4041
- chunk_4a1ddf3fb04e_0002: lines 4042-4923

## Synthesized Findings

### chunk_c90e6e0216e8_0001 lines 1-4041

# Chunk Research: chunk_c90e6e0216e8_0001

Source path: `sources/linux/tools/perf/arch/x86/tests/insn-x86-dat-64.c`
Line range: 1-4041

## Scope

This chunk is the opening generated data segment for the 64-bit x86 instruction decoder test table. It starts with the generator notice and then supplies 2017 `struct test_data` initializers for inclusion by `sources/linux/tools/perf/arch/x86/tests/insn-x86.c` inside `test_data_64[]`.

The content is table data, not standalone C logic. Each entry pairs raw instruction bytes with an expected decoded instruction length, expected Intel PT relative target value, optional Intel PT operation and branch classification strings, and an objdump-style assembly rendering.

## APIs and Data Shape

- The chunk relies on the `struct test_data` layout declared by `insn-x86.c`: `u8 data[MAX_INSN_SIZE]`, `int expected_length`, `int expected_rel`, `const char *expected_op_str`, `const char *expected_branch_str`, and `const char *asm_rep`.
- The generated file is included directly by `insn-x86.c`; it has no enclosing array declaration, no sentinel, and no local type definitions.
- Most entries leave `expected_op_str` and `expected_branch_str` as empty strings, which the harness maps to "no special Intel PT op/branch expectation".
- 55 entries in this line range carry non-empty op/branch expectations. These cover calls, returns, jumps, conditional jumps, and BND/notrack variants, using strings such as `call`, `ret`, `jmp`, `jcc`, `indirect`, `unconditional`, and `conditional`.
- The chunk includes duplicate-looking entries where multiple source mnemonics or aliases assemble to the same bytes, for example repeated `setb`/`setae`, repeated `tvcvtph2ps`, repeated PTWRITE forms, and repeated half-precision conversion cases. These are part of the generated coverage rather than local deduplication candidates.

## Instruction Coverage

- Early scalar/control and conditional encodings: `rdtsc`, `cmovno`, `cmove`, `setcc`, `vmread`, and `vmwrite`.
- AVX-512 mask register operations: `kand*`, `kandn*`, `knot*`, `kor*`, `kxnor*`, `kxor*`, `kadd*`, `kunpck*`, `kmov*`, `kortest*`, `ktest*`, and `kshift*`.
- MMX/SSE/AVX/EVEX vector moves, logical operations, conversions, and broadcasts: `movq`, `vmovdqa*`, `vmovdqu*`, `vpand*`, `vpor*`, `vpxor*`, `vcvt*`, `vpmov*`, `vpbroadcast*`, `vexpand*`, and `vcompress*`.
- AVX-512 integer/vector features: permutes, blends, conflict detection, gather/scatter, masked moves, `vp2intersect*`, `vpopcnt*`, variable shifts/rotates, `vpshld*`, `vpshrd*`, `vpternlog*`, `vplzcnt*`, `vscalef*`, `vrcp*`, `vrsqrt*`, and compare/classify operations.
- Dot-product, BF16, GFNI, VAES, VPCLMULQDQ, FMA, and 4FMAPS families: `vpdpbusd*`, `vpdpwssd*`, `vdpbf16ps`, `vcvtne*bf16`, `gf2p8*`, `vaes*`, `vpclmulqdq`, `vfmsub*`, `vfmadd*`, and 4-operand FMA encodings.
- MPX/bounds encodings: `bndmk`, `bndcl`, `bndcu`, `bndcn`, `bndmov`, `bndldx`, `bndstx`, plus BND-prefixed direct and indirect calls/jumps/returns.
- SHA extensions: `sha1rnds4`, `sha1nexte`, `sha1msg1`, `sha1msg2`, `sha256rnds2`, `sha256msg1`, and `sha256msg2` across register and memory addressing variants.
- Cache, state-save, PT, WAITPKG, direct-store, enqueue, CET, UINTR, PKU, and MSR-list related encodings: `clflushopt`, `clflush`, `clwb`, `cldemote`, `xsave*`, `xrstor*`, `ptwrite*`, `tpause`, `umonitor`, `umwait`, `movdiri`, `movdir64b`, `enqcmd*`, `incssp*`, `rdssp*`, `rstorssp`, `wrss*`, `wruss*`, `setssbsy`, `clrssbsy`, `endbr*`, `rdpkru`, `wrpkru`, `rdmsrlist`, `wrmsrlist`, `urdmsr`, and `uwrmsr`.
- AMX and tile encodings: `ldtilecfg`, `sttilecfg`, `tdpbf16ps`, `tdpbssd`, `tdpbsud`, `tdpbusd`, `tdpbuud`, `tileloadd*`, `tilestored`, `tilerelease`, and `tilezero`.
- AVX10/AVX512-FP16-style half precision coverage begins and dominates the later chunk: `vaddph`, `vaddsh`, `vcmple_oqph`, `vcomish`, many `vcvt*ph*`/`vcvt*sh*` conversions, complex half operations, half FMA/FMSUB/FNMADD/FNMSUB variants, `vfpclassph`, `vgetexp*`, `vgetmant*`, `vmax*`, `vmin*`, `vmovsh`, `vmovw`, `vmul*`, `vrcp*`, `vreduce*`, `vrndscale*`, `vrsqrt*`, `vscalef*`, `vsqrt*`, `vsub*`, and `vucomish`.
- Atomic and compare-exchange-add/prefetch/MSR-adjacent instructions near the end: `aadd`, `aand`, `aor`, `axor`, `cmp*xadd`, `prefetch*`, `prefetchit*`, and initial AVX-ne-conversion entries.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is supplied by the including test harness:

- `test_data_set()` iterates through `test_data_64[]` until a sentinel added after the include in `insn-x86.c`.
- `test_data_item()` calls `insn_decode()` in 64-bit mode and compares `insn.length` against `expected_length`.
- The same item is passed to `intel_pt_get_insn()`, whose `op`, `branch`, and `rel` fields are compared against the table values after `get_op()` and `get_branch()` translate string expectations.

The only control-flow semantics represented inside this data are expectations for decoded instruction classification. Examples include ordinary and BND/notrack indirect calls and jumps, BND direct calls/jumps, BND `retq`, and BND conditional `jne`.

## State and Data Model

The chunk models decoder test cases as immutable constant data once included into `test_data_64[]`. The important state for each row is:

- Raw opcode/prefix/ModRM/SIB/displacement/immediate bytes, including legacy prefixes, REX, VEX, EVEX, operand-size and address-size overrides.
- Expected instruction byte length, ranging from short 2- or 3-byte encodings through 13-byte EVEX/address-size/immediate cases.
- Expected Intel PT operation/branch classification, usually empty, but set for branch-like instructions and some BND-prefixed control-flow forms.
- Expected relative target value, always `0` in this chunk.
- Textual assembly rendering used for diagnostics and traceability to generated objdump output.

The table intentionally stresses 64-bit addressing details: REX register extensions, `%r8` and high vector registers, SIB addressing with scale/index/base, `%rip`-relative prefetch instructions, absolute-looking displacement forms, 32-bit address-size override forms with `%eax`/`%ecx`, and compressed displacement/broadcast EVEX encodings.

## Dependencies

- Generated from `sources/linux/tools/perf/arch/x86/tests/insn-x86-dat-src.c` by `gen-insn-x86-dat.sh` and `gen-insn-x86-dat.awk`; the file header explicitly says not to edit it directly.
- Included by `sources/linux/tools/perf/arch/x86/tests/insn-x86.c` inside `const struct test_data test_data_64[]`.
- Depends on `insn-x86.c` for the `struct test_data` definition, sentinel row, iteration, and validation logic.
- Depends on `MAX_INSN_SIZE`, `u8`, `insn_decode()`, `INSN_MODE_64`, and `struct insn` from Linux x86 instruction decoder headers.
- Depends on Intel PT decoder APIs and enums through `intel_pt_get_insn()`, `struct intel_pt_insn`, `INTEL_PT_OP_*`, and `INTEL_PT_BR_*`.
- The assembly strings depend on the assembler/objdump output used at generation time; changes in disassembler spelling or operand formatting can alter generated text while preserving byte semantics.

## Risks

- Direct edits are fragile because this is generated include data. Manual changes can be overwritten by regeneration or diverge from `insn-x86-dat-src.c`.
- Entry field ordering is positional. A swapped length/op/branch/string field can still compile but make decoder failures hard to diagnose.
- Empty strings are semantically significant: the harness treats `NULL` or empty op/branch strings as expected zero classification. Replacing them with names, or vice versa, changes Intel PT validation.
- Many instruction families share opcodes and differ only by prefix, VEX/EVEX fields, map selection, W bit, vector length, or address-size override. Small byte changes can silently move a case to a different instruction.
- The table intentionally contains aliases and duplicate byte sequences. Deduplicating them would reduce coverage of source-level instruction spelling and generator behavior.
- Several entries exercise newer or obscure ISA extensions. Decoder support in both `insn_decode()` and `intel_pt_get_insn()` must stay aligned with these encodings for the perf test to remain useful.
- The line-range boundary cuts the generated table in the middle of an instruction-family run; this chunk is not a complete logical file or complete coverage family.

## Unresolved Cross-Chunk References

- The `test_data_64[]` array declaration appears before this include in `insn-x86.c`, and the terminating sentinel appears after the include. Neither is present in this chunk.
- The 32-bit companion table `insn-x86-dat-32.c` is outside this chunk and may contain related encodings used by the same test.
- The source generator input `insn-x86-dat-src.c` is outside this chunk; validating why duplicates or specific aliases appear requires checking that source.
- Lines after 4041 continue the AVX-ne-conversion sequence with `vcvtneeph2ps`, `vcvtneobf162ps`, `vcvtneoph2ps`, `vcvtneps2bf16`, and then additional entries such as `erets`/`eretu` and AMX complex tile cases.
- The high-level test harness and decoder implementation determine whether these bytes pass or fail; this chunk only supplies expectations.


### chunk_4a1ddf3fb04e_0002 lines 4042-4923

# Chunk Research: chunk_4a1ddf3fb04e_0002

Source path: `sources/linux/tools/perf/arch/x86/tests/insn-x86-dat-64.c`  
Line range: 4042-4923

## Chunk Role

This chunk is generated initializer data for the 64-bit x86 instruction decoder test vectors used by `sources/linux/tools/perf/arch/x86/tests/insn-x86.c`. It contains 441 `struct test_data` entries and no local functions, macros, declarations, or executable control flow. The parent file header says it is generated by `gen-insn-x86-dat.sh` and `gen-insn-x86-dat.awk` from `insn-x86-dat-src.c` for inclusion by `insn-x86.c`.

Each entry has the implicit field layout defined in `insn-x86.c`:

- `data[MAX_INSN_SIZE]`: instruction bytes.
- `expected_length`: decoded instruction length.
- `expected_rel`: expected relative target displacement, always `0` in this chunk.
- `expected_op_str`: optional Intel PT operation classification string.
- `expected_branch_str`: optional Intel PT branch classification string.
- `asm_rep`: expected disassembly representation used in diagnostics.

## APIs And Data Contract

The chunk is not an API provider in the usual C sense, but it supplies table rows for the `const struct test_data test_data_64[]` initializer in `insn-x86.c`. The generated entries must remain syntactically valid inside that initializer: each row is a brace-enclosed initializer ending with a comma, and the include file intentionally omits any surrounding array declaration or sentinel.

Most entries leave `expected_op_str` and `expected_branch_str` empty, meaning `get_op()` and `get_branch()` in `insn-x86.c` should interpret them as `0`. A few entries in this chunk populate classification fields:

- Lines 4050-4053: `erets` and `eretu` use operation strings `erets`/`eretu` and branch string `indirect`.
- Line 4120: `jmpabs` uses operation string `jmp` and branch string `indirect`.

The instruction text in `asm_rep` is not parsed by this file, but it is the diagnostic identity emitted when length or Intel PT classification checks fail.

## Control Flow

There is no control flow inside this chunk. Runtime flow is supplied by the including test harness:

- `insn-x86.c` includes this file inside `test_data_64[]`.
- `test__insn_x86()` calls `test_data_set(test_data_64, 1)`.
- `test_data_set()` iterates until it reaches a consumer-owned sentinel row with `expected_length == 0`.
- `test_data_item()` decodes each byte sequence with `insn_decode(..., INSN_MODE_64)`, compares `insn.length` with `expected_length`, classifies the instruction with `intel_pt_get_insn()`, and compares Intel PT `op`, `branch`, and `rel` against the expected fields.

This means any malformed row in the chunk can fail the perf x86 instruction decoder test even though the chunk contains no executable statements.

## Instruction Coverage Visible In This Chunk

The chunk begins midstream in newer vector/FPU coverage:

- BF16/FP16 conversion and broadcast examples: `vcvtneeph2ps`, `vcvtneobf162ps`, `vcvtneoph2ps`, `vcvtneps2bf16`.
- ERET branch-like instructions: `erets`, `eretu`.
- AMX/TMUL/FP16 tile instructions: `tcmmimfp16ps`, `tcmmrlfp16ps`, `tdpfp16ps`, plus tile config/load/store operations later.

It then covers a large group of APX/extended-register and EVEX-style encodings:

- Extended general registers such as `%r16` through `%r31`, including `test`, `imul`, `lea`, `add`, `mov`, `sub`, `pushp`, and `popp`.
- BMI-style operations: `bextr`, `blsi`, `blsmsk`, `blsr`, `bzhi`, `pdep`, `pext`, `shlx`, and `shrx`.
- Compare-and-add condition variants such as `cmpbexadd`, `cmpbxadd`, `cmplxadd`, `cmpnbexadd`, `cmpnlexadd`, `cmpoxadd`, `cmppxadd`, `cmpsxadd`, and `cmpzxadd`.
- CRC32 register and memory forms, including byte/word/dword/qword naming variants.
- ENQCMD/ENQCMDS, INVEPT, INVPCID, and INVVPID memory forms.
- Mask register transfers `kmovb`, `kmovd`, `kmovq`, and `kmovw`.
- MOVBE, MOVDIR64B, and MOVDIRI variants with extended registers and address-size override examples.
- AVX/EVEX vector memory/register instructions such as `vbroadcast*`, `vextract*`, `vinsert*`, and `vrndscale*`.
- Shadow-stack/system-oriented stores and reads such as `wrssd`, `wrssq`, `wrussd`, `wrussq`, `urdmsr`, and `uwrmsr`.

The later part of the chunk tests APX three-operand integer and no-flags encodings:

- Three-operand forms for `adc`, `add`, `and`, `or`, `rcl`, `rcr`, `rol`, `ror`, `sar`, `sbb`, `shl`, `shr`, `sub`, and `xor`.
- Double-shift forms `shld` and `shrd`, with immediate and `%cl` counts.
- Repeated rows for some `shl` encodings, visible as duplicate byte/assembly pairs.
- `{nf}` no-flags forms for arithmetic/logical operations, shifts, `imul`, `popcnt`, `andn`, `blsi`, `tzcnt`, `lzcnt`, `idiv`, and `dec`.

The chunk ends with additional extension/system instruction coverage:

- AES key locker style instructions: `loadiwkey`, `encodekey128`, `encodekey256`, `aesenc128kl`, `aesenc256kl`, `aesdec128kl`, `aesdec256kl`, and wide AES forms.
- Atomic memory operations: `aadd`, `aand`, `aor`, and `axor`.
- Address-size override BF16/FP16 conversion rows using `%ecx`.
- Vector dot-product, SHA512, SM3, and SM4 rows such as `vpdp*`, `vpmadd52*`, `vsha512*`, `vsm3*`, and `vsm4*`.
- Prefetch rows using address-size override `%eax` addressing.
- System instructions ending the generated file: `wrmsrns`, `hreset`, `serialize`, `xresldtrk`, `xsusldtrk`, `encls`, `enclu`, `enclv`, `pconfig`, and `wbnoinvd`.

## State And Invariants

The chunk contributes immutable test state once included into `test_data_64[]`. Important invariants visible here:

- `expected_length` must match the byte count in `data`; the consumer checks this for every row.
- `expected_rel` is consistently `0`; this chunk does not test relative displacement extraction.
- Empty classification strings are intentional and map to zero-valued Intel PT expectations.
- Non-empty classification strings must match `get_op()` and `get_branch()` lookup names in `insn-x86.c`.
- The include file depends on an external sentinel after the include; this chunk does not terminate iteration itself.
- Instruction bytes and `asm_rep` are generated artifacts and should stay synchronized with the generator/source input rather than being hand-edited.

## Dependencies

Direct visible dependencies:

- `sources/linux/tools/perf/arch/x86/tests/insn-x86.c` provides `struct test_data`, includes this file, appends extra rows and a sentinel, and executes the decoder checks.
- `sources/linux/tools/perf/arch/x86/tests/gen-insn-x86-dat.sh` and `gen-insn-x86-dat.awk` generate this file from `insn-x86-dat-src.c`.
- The Linux x86 instruction decoder API `insn_decode()` and `struct insn` come from the x86 asm instruction decoding headers included by `insn-x86.c`.
- Intel PT classification is checked through `intel_pt_get_insn()` and `struct intel_pt_insn`.
- The test suite registration path is visible through `arch-tests.c`, which defines the "x86 instruction decoder - new instructions" suite.

## Risks

- This generated file is fragile as C syntax because it is included inside an array initializer. A missing comma, mismatched brace, or inserted declaration would break the including translation unit.
- Length mismatches are easy to introduce if instruction bytes are changed manually; `test_data_item()` treats this as a hard failure.
- Classification strings are free-form string keys. If a row uses a name not recognized by `get_op()` or `get_branch()`, the harness converts it to `-1` and reports a failure.
- The chunk includes emerging or specialized ISA coverage such as APX extended registers, no-flags forms, AMX/tile operations, AES key locker, and newer system instructions. These are high-risk for decoder drift because they depend on exact prefix, map, operand-size, address-size, and register-extension interpretation.
- Some rows intentionally repeat byte/assembly pairs, especially around `shl`. A deduplication pass over generated data could silently reduce intended coverage if duplicates encode a source-level distinction not visible in this chunk.
- The chunk ends at the last generated row, but array termination is outside this file. If the consumer-owned sentinel were removed or moved, iteration would run past valid test data.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the generated 64-bit table; preceding rows define earlier instruction families and the immediately preceding BF16/FP16 sequence context.
- The original authoritative source rows are in `insn-x86-dat-src.c`; this chunk alone cannot identify source annotations or generation decisions that produced duplicate rows or selected operands.
- The consumer appends `rdpkru`, `wrpkru`, `erets`, and `eretu` rows after including this generated file. Because this chunk already contains `erets` and `eretu`, the reason for the duplicate consumer-side ERET rows must be resolved from adjacent harness history or other chunks.
- The final per-file report should merge this chunk with earlier chunks to describe the complete `insn-x86-dat-64.c` table coverage and any file-wide generation patterns.

