# Research: sources/llvm-project/clang/test/CodeGen/builtin-maximumnum-minimumnum.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/llvm-project/clang/test/CodeGen/bitfield-access-pad.c`
Purpose: regression matrix for zero-length bitfield padding and record layout lowering across many ABIs, endiannesses, and unaligned-access policies. Important symbols are `P1`..`P11`, `-fno-bitfield-type-align`, and the `LAYOUT-*`/`CHECK` prefixes validating both emitted LLVM struct types and `CGBitFieldInfo` storage offsets. Integration role: pins Clang CodeGen’s ABI-sensitive bitfield packing rules, especially how zero-width fields of differing base types force or suppress padding. Risk/study note: this file is dense because a single semantic change can be target-correct on one triple and wrong on another; Darwin 32-bit, M68K, strict-align, and ARM64 no-type-align cases are the notable divergence points.

## `sources/llvm-project/clang/test/CodeGen/bitfield-access-unit.c`
Purpose: tests the choice of storage unit size for adjacent bitfields on targets with cheap vs expensive unaligned access, plus 32-bit vs 64-bit ABIs. Key structs `A`..`H` and `A64`..`C64` verify when Clang coalesces fields into `i16`/`i32`/`i64` units versus splitting them, with `LAYOUT-FLEX`, `LAYOUT-STRICT`, and Darwin-specific prefixes encoding policy differences. Integration role: guards the heuristics that trade fewer accesses against alignment legality/performance, including interaction with `packed`, explicit alignment, and mixed field base types. Risk/study note: `H` is especially useful because it shows “strict” mode keeping a 24-bit storage size instead of widening to 32 bits.

## `sources/llvm-project/clang/test/CodeGen/bitfield-assign.c`
Purpose: verifies bitfield assignment expression semantics and load count quality. `struct s0` plus `f0`..`f3` check truncation of assigned results for signed, `_Bool`, and unsigned bitfields, and the RUN lines grep emitted IR for exact load/global-reference counts under `-O0` and their elimination at `-O3`. Integration role: covers both correctness of expression value formation and a codegen micro-optimization against redundant reloads. Risk/study note: compound assignment intentionally needs an extra load, so the test encodes that distinction rather than banning all duplicates.

## `sources/llvm-project/clang/test/CodeGen/bitfield-init.c`
Purpose: smoke-tests initialization of bitfields in structs and unions, including a historical PR (`PR2310`). Important symbols are `const c d = { 1 };`, `struct Token one = { 1 };`, and `union T0` with a bitfield member. Integration role: ensures constant/global and local aggregate initialization paths both accept bitfields and lower cleanly to LLVM IR. Risk/study note: small file, but it covers both struct and union initializers, which often take different frontend paths.

## `sources/llvm-project/clang/test/CodeGen/bitfield-promote.c`
Purpose: checks integer-promotion behavior for unsigned bitfields of width 32, 31, and plain `unsigned`. `f0`..`f2` are constant-foldable and FileCheck asserts the exact returned `i64` values after subtraction and cast. Integration role: guards the frontend’s bitfield lvalue-to-rvalue conversion and signedness rules before IR optimization. Risk/study note: `31`-bit vs `32`-bit unsigned fields intentionally produce different signed results after promotion.

## `sources/llvm-project/clang/test/CodeGen/bitfield.c`
Purpose: end-to-end optimizer-facing regression tests for several bitfield patterns, with and without struct-path TBAA. `f0`..`f4` build mixed-width signed/unsigned/packed layouts and `g0`..`g4` assert each function constant-folds to `1` under `-O3`. Integration role: validates that CodeGen emits semantically correct IR that LLVM can simplify aggressively, regardless of TBAA mode. Risk/study note: `f3` is the richest case because it mixes packed signed fields, chained compound assignments, and truncation.

## `sources/llvm-project/clang/test/CodeGen/bittest-intrin.c`
Purpose: verifies lowering of MSVC bit-test intrinsics across x86_64, ARM, and ARM64 Windows triples. Important APIs are `_bittest*`, `_interlockedbittestand*`, and ARM acquire/release/nf variants; x64 expects inline asm `bt*`/`lock bt*`, while ARM/ARM64 expect byte-address math plus plain loads/stores or `atomicrmw and/or` with the right memory ordering. Integration role: bridges Clang builtin parsing with target-specific IR/asm emission for ABI-compatible Windows intrinsics. Risk/study note: the ARM lowering operates on bytes, so index splitting into high-byte address plus low-bit offset is the core pattern to remember.

## `sources/llvm-project/clang/test/CodeGen/block-3.c`
Purpose: sanity checks blocks codegen for a GNU statement-expression inside a `__block` variable initializer and for empty-struct parameters in block types (`PR13229`). Symbols of interest are the anonymous block in `main`, empty `struct Z`, block typedef `B`, and block invocation `b1(z1)`. Integration role: protects less-common AST forms from crashing or mislowering when nested inside block captures/signatures. Risk/study note: the file is more about “should compile” than precise IR shape.

## `sources/llvm-project/clang/test/CodeGen/block-byref-aggr.c`
Purpose: tests sequencing and byref forwarding correctness when assigning aggregates into `__block` variables. `Agg`, `makeAgg`, `test0`, and `test1` are checked instruction-by-instruction to ensure RHS evaluation happens before looking up the byref forwarding address, and that chained assignments copy the realized temporary into both `b` and `a`. Integration role: covers a subtle interaction between block copy semantics and aggregate assignment lowering. Risk/study note: if forwarding is computed too early, a block copy triggered by the RHS could make the destination stale.

## `sources/llvm-project/clang/test/CodeGen/block-copy.c`
Purpose: checks that a large local array initializer is materialized efficiently when passed to another function. The only observable requirement is that `lookupTable` initialization lowers to a `memcpy` from a constant/global rather than many scalar stores. Integration role: ensures aggregate constant emission and local block copy optimization cooperate. Risk/study note: this is a code quality test, not a semantic one.

## `sources/llvm-project/clang/test/CodeGen/block-with-perdefinedexpr.cpp`
Purpose: verifies `__FUNCTION__`, `__PRETTY_FUNCTION__`, and `__func__` expansion inside C++ blocks, including methods, constructors/destructors, namespaces, and lambdas containing blocks. Key symbols are the generated private string constants whose names encode each block invoke function. Integration role: protects name-generation logic for predefined expressions when nested inside block synthesis and C++ mangling contexts. Risk/study note: the expected strings differ subtly between free functions, methods, and lambda call operators, so this file is a good map of those conventions.

## `sources/llvm-project/clang/test/CodeGen/block-with-predefinedexpr.c`
Purpose: C analogue of predefined-expression handling inside nested blocks. The used global block `spd` contains an inner block that logs `__FUNCTION__`, and FileCheck ensures the generated constant and invoke function names match `spd_block_invoke_2`. Integration role: covers the C path for block-local predefined identifiers. Risk/study note: nested block numbering matters here.

## `sources/llvm-project/clang/test/CodeGen/blocks-1.c`
Purpose: count-based regression test for emitted block runtime helpers across Apple and Windows targets. `test1`..`test7` exercise captured locals, nested blocks, `__block` scalars/aggregates/function pointers, and cases that should or should not need copy/dispose helpers; RUN lines grep exact counts for `_Block_object_dispose`, helper thunks, and byref copy/dispose routines. Integration role: keeps block runtime emission stable and prevents helper over/under-generation. Risk/study note: this is sensitive to runtime ABI differences, hence separate Windows counts.

## `sources/llvm-project/clang/test/CodeGen/blocks-aligned-byref-variable.c`
Purpose: ensures `__block` variables with explicit or natural stronger alignment compile correctly on 64-bit and 32-bit Darwin. Important cases are `typedef int __attribute__((aligned(32))) ai;` and `__block double a`. Integration role: protects block byref-layout code against alignment bugs. Risk/study note: no FileCheck means this is a compile-success regression for layout/alignment handling.

## `sources/llvm-project/clang/test/CodeGen/blocks-seq.c`
Purpose: sequencing test for assignments to a captured `__block int`. `foo` performs `i = rhs();` and `i += rhs();`, and FileCheck ensures the RHS call happens before the forwarding-pointer lookup/load in each case. Integration role: guards evaluation order in byref assignment codegen. Risk/study note: similar in spirit to `block-byref-aggr.c`, but scalar and simpler.

## `sources/llvm-project/clang/test/CodeGen/blocks-windows.c`
Purpose: verifies how `_NSConcreteStackBlock` is declared/imported/exported on Windows under different declaration forms, `dllimport`/`dllexport` attributes, and `-static-libclosure`. The single function `g` forces block emission, while preprocessor modes change whether `_NSConcreteStackBlock` should be `external dso_local dllexport`, `external dllimport`, or plain external. Integration role: pins ABI-visible global linkage for the blocks runtime on Windows triples. Risk/study note: this is mostly linkage-attribute plumbing, but wrong lowering would break runtime symbol resolution.

## `sources/llvm-project/clang/test/CodeGen/blocks.c`
Purpose: broad regression suite for block IR generation, descriptors, signatures, copy/destroy helpers, special syntax, and capture layout. Important pieces include global block `f`, byref capture helper checks, optional signature-string emission via `-fdisable-block-signature-string`, odd syntaxes like `ftype ^test2`, and padding/alignment cases in `f4`/`f5`. Integration role: this is a core “blocks ABI and IR shape” test touching descriptors, helper thunks, global vs stack blocks, and capture metadata. Risk/study note: because it spans many behaviors, failures here often mean a broad block-lowering refactor changed layout assumptions.

## `sources/llvm-project/clang/test/CodeGen/blocksignature.c`
Purpose: tests emission of Objective-C block signature strings for global and local blocks on x86_64 and i386 Darwin. Symbols of interest are `global`, `foo`, and the descriptor constants carrying strings like `v8@?0` or `i12@?0c4f8`. Integration role: locks down ABI-visible block descriptor contents and flag bits such as `BLOCK_HAS_OBJC_TYPE`. Risk/study note: the disabled `#if 0` runtime helper explains how the checked layout is consumed.

## `sources/llvm-project/clang/test/CodeGen/blockstret.c`
Purpose: validates block flags/signatures for blocks that return large structs and therefore use structure-return conventions. `BigStruct_t`, global block `global`, local block in `foo`, and `usesStruct` together check `BLOCK_USE_STRET` plus `BLOCK_HAS_OBJC_TYPE`, with target-specific expectations for x86_64/i386 versus arm64. Integration role: protects block ABI flag selection for aggregate returns. Risk/study note: arm64 differs by not setting the global block’s stret flag the same way as older Darwin ABIs.

## `sources/llvm-project/clang/test/CodeGen/blockwithlocalstatic.c`
Purpose: checks naming/emission of function-local statics declared inside blocks. `block`, `block1`, and `block2` each define a local static `test`, and FileCheck ensures distinct internal globals such as `@block_block_invoke.test`. Integration role: avoids symbol-collision or scoping bugs for block-local statics. Risk/study note: numbering of invoke functions is part of the observable naming convention.

## `sources/llvm-project/clang/test/CodeGen/bool-bitfield.c`
Purpose: regression for assigning ordinary `unsigned char` bitfields into `_Bool` bitfields inside a larger struct. `kcmd_setParams` copies four one-bit fields from local packed `msg` into global `params`. Integration role: ensures bool-bitfield stores normalize source bits correctly instead of preserving arbitrary nonzero payloads. Risk/study note: the original bug source was GCC PR19331; the file is compile-only, so correctness is encoded indirectly by the lowered bool conversions.

## `sources/llvm-project/clang/test/CodeGen/bool-convert.c`
Purpose: checks that `_Bool` is represented in memory as `i8`, not LLVM `i1`, for globals, arrays, pointers, and allocas. `test1`..`test6` are simple declarations/functions with FileCheck on emitted types. Integration role: guards ABI-correct storage representation of C `_Bool`. Risk/study note: distinction between in-register `i1` and in-memory `i8` is fundamental across many later tests.

## `sources/llvm-project/clang/test/CodeGen/bool-init.c`
Purpose: verifies global `_Bool` initialization uses storage type `i8`. The single declaration `_Bool test = &test;` should emit `i8 1`, proving pointer-to-bool constant initialization is normalized in memory form. Integration role: complements `bool-convert.c` for initializer lowering. Risk/study note: tiny but ABI-visible.

## `sources/llvm-project/clang/test/CodeGen/boolassign.c`
Purpose: smoke test for boolean assignment in a short-circuit expression. `testBoolAssign` assigns `ss = ss && ss` inside an `if`, ensuring CodeGen handles reuse of the same scalar as lvalue/result without crashing. Integration role: compile-success regression around boolean conversion/assignment sequencing. Risk/study note: no explicit FileCheck means the bug was likely structural.

## `sources/llvm-project/clang/test/CodeGen/bounds-checking-fam.c`
Purpose: matrix test for array-bounds sanitizer behavior on flexible-array-like members under `-fstrict-flex-arrays=0..3`, in both C and C++. Key records are `Incomplete`, `Zero`, `One`, `Two`, `Three`, union variants, macro-sized `Macro`, plus C++ non-standard-layout/template cases; each accessor checks whether `__ubsan_handle_out_of_bounds_abort` is emitted. Integration role: defines Clang’s policy for when trailing constant-size arrays are treated as flexible and exempt from bounds checks. Risk/study note: the strictness ladder is the main study point: `[0]` is most permissive, `[3]` treats only true incomplete arrays as flexible.

## `sources/llvm-project/clang/test/CodeGen/bounds-checking-fam.cpp`
Purpose: C++ regression that disables bounds checks on a trailing `[1]` member in a derived class even though the class lacks standard layout. `S : C` with `tail[1]` and `test_one` enforce the permissive `STRICT-0` behavior. Integration role: keeps C++ FAM heuristics aligned with existing extension expectations. Risk/study note: this intentionally accepts a non-standard-layout class as FAM-like.

## `sources/llvm-project/clang/test/CodeGen/bounds-checking.c`
Purpose: general sanitizer regression suite for array/local-bounds trapping and merge behavior. `f1`..`f9` cover VLA bounds, constant in-bounds/out-of-bounds accesses, `no_sanitize("bounds")`, union flexible-array exemptions, merged vs unmerged traps at `-O3`, and a `va_list`-containing struct address calculation. Integration role: ties frontend instrumentation decisions to exact IR trap placement and sanitizer options. Risk/study note: the RUN lines explicitly distinguish driver defaults from `clang_cc1` defaults for sanitize-merge.

## `sources/llvm-project/clang/test/CodeGen/bpf-O0.c`
Purpose: compile-only BPF regression for debug-enabled `-O0` lowering of `__builtin_btf_type_id` and `__builtin_preserve_type_info`. `foo` combines both builtins using `struct ss`. Integration role: ensures the unoptimized BPF pipeline still accepts these introspection builtins. Risk/study note: no IR assertions; failure mode was likely a crash or verifier issue.

## `sources/llvm-project/clang/test/CodeGen/bpf-abiinfo.c`
Purpose: checks BPF ABI lowering for small integer return types. `foo_bool`, `foo_char`, `foo_short`, and `foo_int` assert calls preserve `i1`, `i8`, `i16`, and `i32` return types rather than widening them unexpectedly, under both normal and experimental ABI lowering. Integration role: locks down scalar return ABI semantics for BPF. Risk/study note: important because BPF is register-based and silent widening can change verifier-visible IR.

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-bpf-fastcall-1.c`
Purpose: verifies propagation of the `bpf_fastcall` attribute to function declarations, function-pointer globals, and call sites. `test`, `ptr`, and `foo` are checked so both direct and indirect calls carry the `"bpf_fastcall"` call attribute, while the declaration has the function attribute. Integration role: ensures the frontend preserves BPF-specific calling-convention metadata in IR. Risk/study note: indirect calls are the easy place to drop the attribute accidentally.

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-1.c`
Purpose: tests `__attribute__((preserve_access_index))` on a struct with an anonymous union and nonzero-stride array access. `test` should emit `llvm.preserve.struct.access.index`, `array.access.index`, and `union.access.index` in the expected chain for `arg->a + arg[1].b`. Integration role: validates CO-RE relocation metadata insertion for basic member/array/union traversal. Risk/study note: the attribute is on the record type, not on individual expressions.

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-2.c`
Purpose: same feature, focused on array subscript access inside both struct member arrays and union member arrays. `test` verifies a struct access, then array index `2`, then union access, then nested array index `2` for `arg->c[2]`. Integration role: covers array-of-scalars lowering under preserve-access-index. Risk/study note: both array intrinsics carry a dimension operand and chosen index.

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-3.c`
Purpose: chained-record test where all records carry the attribute. `__s3 -> a -> b[2].c` should emit preserve intrinsics at every struct/union/array step. Integration role: shows full recursive propagation when every named type is relocatable. Risk/study note: useful as the “all attributed” baseline for the next variants.

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-4.c`
Purpose: negative/partial propagation case where outer `s3` and inner `s1` lack the attribute but `s2` has it. FileCheck requires no preserve intrinsic for the unattributed struct layers while still preserving the union/array path within `s2`. Integration role: documents that preserve-access-index is not inferred transitively across unattributed records. Risk/study note: this boundary behavior is easy to get wrong in recursive codegen.

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-5.c`
Purpose: partial propagation case where the inner record `s1`, the union field in `s2`, and outer `s3` are attributed, but `s2` itself is not. Expected IR preserves outer `s3`, skips a struct preserve for `s2`, preserves the attributed union, then preserves array and inner struct access. Integration role: clarifies that field attributes can re-enable preservation even if the containing record lacks it. Risk/study note: distinguishes record attributes from field attributes.

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-6.c`
Purpose: positive case where both outer and inner records plus the union field are attributed. The chain `arg->a.b[2].c` should preserve at every layer. Integration role: complements files 3–5 by showing maximal propagation with mixed record/field annotations. Risk/study note: effectively the fully explicit form.

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-7.c`
Purpose: verifies that forward declarations carrying `__reloc__` are enough for later definitions to participate in preserve-access-index lowering. `struct __reloc__ s1;` etc. plus later plain definitions still yield full preserve intrinsic chains. Integration role: covers attribute attachment via forward decls rather than definition-site spelling. Risk/study note: important for real headers where attributes may appear on declarations only.

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-8.c`
Purpose: similar to file 7, but with plain forward declarations and attributes only on later definitions. Expected result is still full preservation through `s3 -> s2 -> union -> array -> s1`. Integration role: confirms definition-site attributes suffice without attributed forward decls. Risk/study note: together with file 7, it brackets both declaration-order patterns.

## `sources/llvm-project/clang/test/CodeGen/bpf-decl-tag-extern-func-args.c`
Purpose: checks BTF declaration tags on extern function parameters are emitted into debug metadata. `foo`, `bar`, and `buz` use `__attribute__((btf_decl_tag(...)))`, and FileCheck matches `!DILocalVariable` annotations and retainedNodes on each extern `DISubprogram`. Integration role: protects BPF debug-info fidelity for annotated function arguments even without definitions. Risk/study note: unnamed parameter tagging (`buz`) is included.

## `sources/llvm-project/clang/test/CodeGen/bpf-inline-asm.c`
Purpose: validates inline-asm constraint lowering on BPF, including generic `r` and 32-bit `w` constraints under ALU32/v3 support. `test_generic_constraints` checks 32-bit and 64-bit values pick the right IR operand widths, while `test_constraint_w` checks `=w,w` is preserved. Integration role: ensures frontend constraint parsing matches BPF register classes and width semantics. Risk/study note: the same `"r"` constraint is width-sensitive based on operand type.

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-access-index-2.c`
Purpose: negative test showing that plain address-taking through a macro `_(&arg->c[3].b)` does not trigger preserve-access-index intrinsics unless the builtin is used. Integration role: separates ordinary debug-info/codegen from explicit CO-RE relocation instrumentation. Risk/study note: absence of intrinsics is the assertion.

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-access-index.c`
Purpose: positive counterpart to the previous file using `#define _(x) (__builtin_preserve_access_index(x))`. `test` must emit struct/array/union preserve intrinsics and no residual builtin call text. Integration role: validates explicit builtin lowering for CO-RE relocation anchors. Risk/study note: this is the canonical direct-builtin case.

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-arr.c`
Purpose: tests `__attribute__((preserve_static_offset))` on BPF for array-member access. `struct foo` is marked `__ctx`, and `arr_access` should call `llvm.preserve.static.offset` before ordinary GEPs to `b[2].a`. Integration role: preserves static offset provenance for later BPF transformations while keeping normal IR addressing. Risk/study note: the intrinsic wraps the base pointer once, not every subaccess.

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-bitfield.c`
Purpose: same feature for a bitfield lvalue store. `lvalue_bitfield` on `struct foo { unsigned a:1; } __ctx;` must first call `llvm.preserve.static.offset`, then perform the usual load-mask-or-store sequence. Integration role: ensures static-offset preservation composes with bitfield lowering. Risk/study note: bitfields are a good stress case because access is not a simple GEP+store.

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-lvalue.c`
Purpose: same feature for a simple field store. `lvalue` should call `llvm.preserve.static.offset`, GEP to `a`, then store `42`. Integration role: baseline coverage for non-bitfield lvalue access. Risk/study note: simplest preserve_static_offset example.

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-non-bpf.c`
Purpose: negative test proving `preserve_static_offset` is ignored on non-BPF targets. `bar` accesses `p->a`, and FileCheck ensures no preserve intrinsic is emitted on x86_64. Integration role: documents target gating for the attribute. Risk/study note: important to avoid leaking BPF-only intrinsics into generic IR.

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-pai.c`
Purpose: verifies `preserve_static_offset` and `preserve_access_index` can coexist on the same BPF record without interfering during IR generation. `bar` on `struct foo __ctx __pai` should emit the static-offset intrinsic and then a normal GEP/load. Integration role: protects composability of two BPF-specific address-preservation mechanisms. Risk/study note: this file only checks IR generation stage, not later CO-RE rewriting.

## `sources/llvm-project/clang/test/CodeGen/bpf-stack-protector.c`
Purpose: ensures stack protector options are ignored, with warnings, for BPF targets and do not add `ssp` attributes. `test1` contains a variable-length array to look like a stack-protector candidate, while RUN lines cover `-fstack-protector`, `-all`, and `-strong`. Integration role: locks down unsupported-feature diagnostics and attribute absence for BPF. Risk/study note: the function body is intentionally “stack-protector-worthy” to make the absence meaningful.

## `sources/llvm-project/clang/test/CodeGen/bpf-struct-argument.c`
Purpose: tests BPF ABI lowering for struct arguments of different sizes, including empty structs, coercion into integer arrays, and byval passing. `foo1`, `foo2`, and calls in `foo3` check that `t2` becomes `i32`, `t3` becomes `[2 x i64]`, and large `t4` is passed byval. Integration role: defines frontend IR signature shaping for aggregate parameters on BPF. Risk/study note: both normal and experimental ABI lowering must agree.

## `sources/llvm-project/clang/test/CodeGen/bpf-union-argument.c`
Purpose: union analogue of the previous file. `foo1` and `foo2` verify coercion of `union t2` to `i64`, `union t3` to `[2 x i64]`, and large `union t4` byval, with matching call sites in `foo3`. Integration role: covers union-size/classification rules in BPF ABI lowering. Risk/study note: anonymous-struct members inside unions do not change the ABI expectation.

## `sources/llvm-project/clang/test/CodeGen/branch-on-bool.c`
Purpose: regression that short-circuit boolean control flow does not create an unnecessary PHI when branching on `a && b`. `fold_if` simply dispatches to `foo` or `bar`, and FileCheck bans `phi`. Integration role: keeps frontend CFG generation for boolean branches clean. Risk/study note: minimalist quality check.

## `sources/llvm-project/clang/test/CodeGen/branch-target-layout.c`
Purpose: checks that emitted IR basic-block order preserves source-order bias for backend layout, independent of branch inversion. `test1` and `test2` verify the call order in IR corresponds to the lexical then/else/callc flow. Integration role: stabilizes frontend block emission order as a hint to later code layout. Risk/study note: comments explicitly note branch label order is not the point.

## `sources/llvm-project/clang/test/CodeGen/builtin-abs.c`
Purpose: verifies builtin absolute-value functions lower to LLVM `llvm.abs.*` intrinsics with the poison-on-overflow flag set true. `absi`, `absl`, and `absll` cover `int`, `long`, and `long long`. Integration role: ensures builtins map to canonical IR instead of open-coded control flow. Risk/study note: both `long` and `long long` happen to use `i64` on the chosen target.

## `sources/llvm-project/clang/test/CodeGen/builtin-align-array.c`
Purpose: tests `__builtin_align_down`, `align_up`, and `is_aligned` on pointers derived from array elements, ensuring array-to-pointer decay is handled correctly. `test_array` and `test_array_should_not_mask` check `llvm.ptrmask` generation, boundary adjustment, and constant-folding when the array itself has known alignment. Integration role: validates builtin lowering on common pointer provenance patterns. Risk/study note: comments note missed folds for some no-op align_up/down cases.

## `sources/llvm-project/clang/test/CodeGen/builtin-align-assumption.c`
Purpose: ensures alignment knowledge introduced by alignment builtins propagates to later IR consumers, specifically `llvm.memcpy`. `align_up` aligns a pointer argument to 64 before `__builtin_memcpy`, and FileCheck expects the destination operand to carry `align 64`. Integration role: connects frontend alignment builtins to optimizer-visible memory attributes. Risk/study note: this is about downstream metadata quality, not just the builtin call itself.

## `sources/llvm-project/clang/test/CodeGen/builtin-align.c`
Purpose: comprehensive lowering test for `__builtin_is_aligned`, `align_up`, and `align_down` over pointer and integer-like source types. The `TYPE` macro selects `void*`, `float*`, `long`, or `unsigned short`, and checks cover constant initializers plus per-type masking/truncation logic, including pointer lowering via `llvm.ptrmask`. Integration role: defines the generic lowering scheme for these builtins and how alignment operands widen or truncate. Risk/study note: the `unsigned short` mode is specifically guarding against incorrect zext instead of trunc.

## `sources/llvm-project/clang/test/CodeGen/builtin-allow-runtime-check.cpp`
Purpose: checks lowering of `__builtin_allow_runtime_check` to `llvm.allow.runtime.check(metadata !"mycheck")`. `test` and `test_twice` ensure each source invocation becomes a separate intrinsic call and ordinary boolean composition happens around the results. Integration role: protects a newer builtin-to-intrinsic mapping. Risk/study note: repeated identical strings are not CSE’d here.

## `sources/llvm-project/clang/test/CodeGen/builtin-allow-sanitize-check-lower.c`
Purpose: verifies the higher-level builtin `__builtin_allow_sanitize_check("address")` constant-folds after inlining based on function sanitizer state. `check()` is always_inline; `test_sanitize` should return `true`, while `test_no_sanitize` should return `false`, with no remaining `llvm.allow.sanitize.address` call. Integration role: covers post-inlining simplification of sanitize-check queries. Risk/study note: this is not the raw intrinsic-emission test; it is the lowered/folded behavior.

## `sources/llvm-project/clang/test/CodeGen/builtin-allow-sanitize-check.c`
Purpose: raw emission matrix for `__builtin_allow_sanitize_check` under different sanitizer configurations. `test_address`, `test_thread`, `test_memory`, `test_hwaddress`, and kernel variants verify only the active sanitizer family lowers to `llvm.allow.sanitize.*`, while all other cases become `false`. Integration role: maps string names to sanitizer-specific intrinsics and feature gating. Risk/study note: `kernel-address` aliases AddressSanitizer and `kernel-memory` aliases MemorySanitizer in this API.

## `sources/llvm-project/clang/test/CodeGen/builtin-assume-aligned.c`
Purpose: tests `__builtin_assume_aligned` and the `assume_aligned` function attribute. `test1`..`test4` verify `llvm.assume` operand bundles with alignment and optional offset; `test5`/`test6` show direct call-site alignment attributes or post-call assumes from function declarations; `pr43638` covers a 64-bit alignment constant. Integration role: ensures frontend alignment assumptions become optimizer-visible metadata. Risk/study note: zero offset and omitted offset intentionally use different operand-bundle forms.

## `sources/llvm-project/clang/test/CodeGen/builtin-assume-dereferenceable.c`
Purpose: checks lowering of `__builtin_assume_dereferenceable` to `llvm.assume` with `"dereferenceable"` operand bundles. `test1`..`test5` cover constant sizes and several integer/float source types for the byte count. Integration role: gives the optimizer dereferenceability facts derived from source builtins. Risk/study note: non-integer counts are explicitly converted (`fptoui` for float), so type-conversion behavior is part of the contract.

## `sources/llvm-project/clang/test/CodeGen/builtin-assume-separate-storage.c`
Purpose: validates `__builtin_assume_separate_storage` lowering to `llvm.assume` with `"separate_storage"` bundles. `test1` checks ordinary use, and `test2` proves arguments are always evaluated, even for `nonconst()`, unlike side-effect-dropping behavior of plain assume. Integration role: exposes alias-separation assumptions to the optimizer with strict operand evaluation semantics. Risk/study note: evaluation behavior is the subtle part here.

## `sources/llvm-project/clang/test/CodeGen/builtin-assume.c`
Purpose: basic lowering test for `__builtin_assume` / MSVC `__assume`. `test1` shows assumptions on pure/const expressions become `llvm.assume`, while expressions with side effects (`++i`, `nonconst()`) generate nothing. Integration role: preserves the rule that assume conditions are only used when side-effect-free. Risk/study note: the test deliberately mixes pointer nullness, `const`, and `pure` calls to show accepted sources.

## `sources/llvm-project/clang/test/CodeGen/builtin-attributes.c`
Purpose: checks builtin library calls inherit appropriate IR attributes and control-flow semantics. `f0` ensures varargs declaration shape for `printf`, `f1` expects `exit` to be followed by `unreachable`, `f2` checks `__builtin_strstr` is `nounwind`, and `f3` verifies `frexp`, `modf`, and `remquo` variants are not marked `readnone` because they write through pointer arguments. Integration role: maintains correct call attributes for builtin and libc-bound calls. Risk/study note: the asm labels on `modf*` intentionally disable intrinsic folding so call attributes stay visible.

## `sources/llvm-project/clang/test/CodeGen/builtin-bpf-btf-type-id.c`
Purpose: verifies `__builtin_btf_type_id` lowers to `llvm.bpf.btf.type.id` with the right kind codes and attached debug type metadata. `test1`/`test2` cover `int` and `int*`; `test3` covers direct struct and typedef’d struct expressions. Integration role: ties BPF type-ID generation to DWARF/BTF metadata identity. Risk/study note: the `!llvm.preserve.access.index` attachment carries the chosen type node, which is the real payload here.

## `sources/llvm-project/clang/test/CodeGen/builtin-complex.c`
Purpose: checks `__builtin_complex` initialization and return lowering for multiple scalar element types. `global` verifies constant aggregate emission for `_Complex T`, and `test` checks the frontend stores real and imaginary parts into the returned pair structure. Integration role: confirms complex builtins operate uniformly across `float`, `double`, `long double`, and `__float128`. Risk/study note: target-specific IR element types differ, but the aggregate shape is always `{T, T}`.

## `sources/llvm-project/clang/test/CodeGen/builtin-constant-p.c`
Purpose: large regression suite for `__builtin_constant_p` across locals, pointers, aggregates, arrays, functions, statement-expressions, inline calls, and macros. Important symbols include `test0`..`test15`, global constants `c`/`c_arr`, and macro `assign`; checks distinguish cases folded to `0`/`1` from those lowered via `llvm.is.constant.i32`. Integration role: defines Clang’s constant-evaluation boundary for this GCC-compatible builtin. Risk/study note: `__builtin_constant_p` does not evaluate side effects, as shown by `test15`.

## `sources/llvm-project/clang/test/CodeGen/builtin-count-zeros.c`
Purpose: verifies `__builtin_ctz` and `__builtin_clz` lower to `llvm.cttz`/`llvm.ctlz` with the correct “is_zero_undef” flag per target. On x86_64 the flag is `true`; on ARM it is `false`. Integration role: ties builtin semantics to target guarantees about zero inputs. Risk/study note: the target-dependent flag materially changes optimizer behavior.

## `sources/llvm-project/clang/test/CodeGen/builtin-counted-by-ref.c`
Purpose: tests `__builtin_counted_by_ref` for flexible array members and pointer members annotated with `counted_by(...)`. `test1`, `test2`, `test4`, and `test5` verify the builtin resolves to the controlling count field, even through nested anonymous aggregates or inner named structs; `test3` shows generic code can detect unsupported cases and ignore the builtin result. Integration role: supports safer allocation/init patterns for counted flexible members. Risk/study note: offset computation to the count field is the core behavior, and `test5` specifically guards lexical-context resolution for nested named structs.

## `sources/llvm-project/clang/test/CodeGen/builtin-cpu-is.c`
Purpose: checks x86 `__builtin_cpu_is` lowering against the runtime-populated `@__cpu_model` structure. Functions like `intel`, `amd`, `atom`, `barcelona`, and `nehalem` inspect different struct words/offsets and compare against expected vendor/family/model IDs. Integration role: maps user-facing CPU names to exact runtime model encodings. Risk/study note: some names hit vendor field 0, some family field offset 4, some model field offset 8.

## `sources/llvm-project/clang/test/CodeGen/builtin-cpu-supports.c`
Purpose: cross-target regression for `__builtin_cpu_supports` / `__builtin_cpu_is` on x86_64, PPC, and RISC-V. `main`, `baseline`/`v2`/`v3`/`v4`, `test_ppc`, and `test_riscv` check that the frontend calls the right init helper and probes the right global feature words or PPC fixed-address loads with correct bitmasks/IDs. Integration role: defines frontend lowering of CPU feature queries to each target’s runtime contract. Risk/study note: this is target-runtime ABI codegen, not compile-time target-feature folding.

## `sources/llvm-project/clang/test/CodeGen/builtin-dump-struct.c`
Purpose: exhaustive IR check for `__builtin_dump_struct`. `struct A` spans scalars, pointers, arrays, nested struct/anonymous struct/union members, bitfields, and complex numbers; `test` ensures the builtin expands into a sequence of `printf` calls with the correct format strings, type names, field names, and field extraction logic. Integration role: locks down source-to-runtime pretty-print expansion rather than an LLVM intrinsic. Risk/study note: bitfield extraction and nested-struct recursion are the most informative subcases.

## `sources/llvm-project/clang/test/CodeGen/builtin-expect-with-probability.cpp`
Purpose: tests optimized lowering of `__builtin_expect_with_probability` to `llvm.expect.with.probability` in C++. `expect_taken`, `expect_not_taken`, templated `expect_taken_template`, side-effecting expected values, and switch conditions all ensure the intrinsic is only emitted at `-O1` and preserves side effects. Integration role: provides branch-probability metadata plumbing from source builtin to IR intrinsic. Risk/study note: both the compared value and expected value may have runtime computation, and that evaluation must remain intact.
