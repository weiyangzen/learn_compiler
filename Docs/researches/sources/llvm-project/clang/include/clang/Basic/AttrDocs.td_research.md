# Research: sources/llvm-project/clang/include/clang/Basic/AttrDocs.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/include/clang/Basic/AttrDocs.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/Basic/AttrDocs.td/chunk-d15916dc31d7-00001-of-00002_research.md` |
| 2 | 262144-396888 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/Basic/AttrDocs.td/chunk-d15916dc31d7-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d15916dc31d7-00001-of-00002`

## `sources/llvm-project/clang/include/clang/Basic/AttrDocs.td`

This chunk is a TableGen documentation source for Clang attributes. It defines `Documentation` and `DocumentationCategory` records consumed by `clang-tblgen -gen-attr-docs` to generate `clang/docs/AttributeReference.rst`, which is then built by Sphinx. `GlobalDocumentation.Intro` embeds the generated-file warning and top-level RST structure.

Important symbols are the many `def *Docs : Documentation` records. Each typically sets `Category`, optional `Heading`/`Label`, and `Content` containing reStructuredText. Categories include built-ins such as `DocCatFunction`, `DocCatVariable`, `DocCatType`, `DocCatStmt`, `DocCatDecl`, plus local categories like `DocCatAMDGPUAttributes`, `DocCatCallingConvs`, `DocCatConsumed`, `DocCatTypeSafety`, `DocOpenCLAddressSpaces`, `NullabilityDocs`, and `SwiftDocs`.

The file documents a broad compiler surface: code placement and retention (`section`, `model`, `used`, `retain`), initialization and TLS (`init_priority`, `init_seg`, `tls_model`), target/offload attributes for SYCL/OpenCL/AMDGPU/BPF/RISC-V/ARM/MIPS/AVR/x86, optimizer controls (`noinline`, `optnone`, `flatten`, loop pragmas), diagnostics (`enable_if`, `diagnose_if`, `format`, `format_matches`), sanitizer/CFI controls, nullability, Swift import/ABI attributes, Objective-C metadata attributes, and ABI-affecting C++ layout/calling features.

Dependencies are mostly declarative: names like `Documentation`, `DocumentationCategory`, and `DocCatFunction` must be defined elsewhere in the Clang TableGen attribute infrastructure. The visible build instructions depend on `clang-tblgen`, `Attr.td`, the Clang include path, and Sphinx. The content also includes many external documentation links, but they are emitted as docs, not used as build-time code dependencies.

Its integration role is documentation generation, not semantic implementation. Attribute behavior is implemented elsewhere, but this file is the user-facing reference tied to Clang’s attribute definitions. The `Heading` values control generated section names, while `Label` creates cross-reference anchors used by other Clang docs.

ABI and binary-tooling relevance is high in the documented content. Examples include `dllexport`/`dllimport`, calling conventions, `asm` labels, target multiversioning and IFUNC aliases, `trivial_abi`, `no_unique_address`, pointer authentication, Swift calling conventions, interrupt handlers, BTF/BPF debug metadata, CFI salt/jump-table behavior, and attributes that affect emitted sections, linkage, unwind tables, stack protectors, or sanitizer instrumentation.

Risks are mostly documentation-source risks: malformed RST, broken code-block indentation, bad anchors, or inconsistent headings can break generated docs. Several docs explicitly warn about unstable ABI or implementation details, including `enable_if` mangling, `pass_object_size` mangling, `target_clones` `.ifunc` aliases, `objc_class_stub`, `trivial_abi`, and Swift ABI treatment attributes. The visible chunk ends mid-`SuppressDocs`, so this is only a partial view of the file.

Study notes: read this as the generated Attribute Reference source map. For any attribute, track its `def` name, category, spelling in `Heading`, and any stated diagnostics, target restrictions, ABI effects, and query macros such as `__has_attribute`. When changing it, validate with `clang-tblgen -gen-attr-docs` and Sphinx as described in the file header.

### Chunk 2: `chunk-d15916dc31d7-00002-of-00002`

## `sources/llvm-project/clang/include/clang/Basic/AttrDocs.td`

This chunk defines Clang attribute documentation records in TableGen. Each `def ... : Documentation` or `DocumentationCategory` entry supplies generated reference text for an attribute or group of attributes. The visible portion is documentation-only source: it describes semantics, spelling, examples, target restrictions, diagnostics, ABI effects, and links used by Clang’s generated attribute docs.

Important symbols include many `*Docs` records categorized by `DocCatFunction`, `DocCatDecl`, `DocCatType`, `DocCatVariable`, `DocCatStmt`, `DocCatField`, `DocCatCallingConvs`, or custom categories such as `HandleDocs`, `DocCatArmSmeAttributes`, `DocHLSLSemantics`, and `DocCatNonBlockingNonAllocating`. Some entries override generated names with `let Heading = ...`, such as `BuiltinAliasDocs`, `AlwaysInlineDocs`, `ErrorAttrDocs`, `CodeAlignAttrDocs`, `HLSLLoopHintDocs`, and `HLSLMatrixLayoutDocs`. `let Label` appears for `PreferredTypeDocumentation`, giving a stable documentation anchor.

The chunk covers attributes with direct ABI or codegen relevance: `abi_tag`, `ifunc`, `preserve_most`, `preserve_all`, `preserve_none`, RISC-V vector calling conventions, `patchable_function_entry`, hot/cold annotations, Objective-C direct dispatch, WebAssembly import/export attributes, CFI suppression, static destructor control, callback metadata, GNU inline semantics, speculative load hardening controls, CFG suppression, CUDA/HIP kernel/resource attributes, Arm SVE/MVE/CMSE/SME attributes, `always_inline`, custom `error`/`warning`, `zero_call_used_regs`, HLSL shader attributes, Vulkan/SPIR-V binding attributes, weak symbols, function return thunks, coroutine optimization/lifetime attributes, flexible-array `counted_by`, function-effect attributes, layout randomization, `ms_struct`, and custom personality routines.

Dependencies are mostly documentation infrastructure dependencies: the file relies on TableGen classes like `Documentation` and `DocumentationCategory`, predefined doc categories, and reStructuredText/Sphinx syntax embedded in `let Content = [{ ... }]`. It also references external specs and docs by URL, but the visible source does not import code or define implementation logic. Attribute behavior described here must correspond to definitions elsewhere, likely in Clang attribute TableGen/semantic/codegen files, but those are not visible in this chunk.

Its integration role is to provide canonical user-facing documentation for Clang attributes. The records likely feed generated Clang attribute reference pages and must stay synchronized with parser support, semantic diagnostics, target lowering, optimizer metadata, ABI rules, and sanitizer/static-analysis behavior. Many entries document subtle compiler contracts, such as CFI jump-table behavior, `callback` LLVM metadata, coroutine frame destruction assumptions, SME state management, and target-specific calling conventions.

Risks are primarily documentation drift and malformed generated docs. Because this file encodes user-visible semantics, stale text can mislead users about security-sensitive attributes like `no_speculative_load_hardening`, `guard(nocf)`, `cfi_unchecked_callee`, `zero_call_used_regs`, and handle ownership annotations. Several entries include typos or wording issues visible in the chunk, such as “buitins”, “explcit”, “explcitly”, “innstrumentation”, “implemenation”, and “attributo suppress”. There are also places where target support, ABI stability, and shader model versions are time-sensitive and need updates when implementation changes.

Study notes: read each documentation record as declarative metadata, not executable behavior. The main fields to track are `Category`, optional `Heading`, optional `Label`, and `Content`. For compiler behavior, treat these docs as an index into implementation areas: semantic checking, static analyzer behavior, LLVM IR metadata, codegen target lowering, debug info, sanitizer integration, and generated documentation. For ABI/binary-tooling study, prioritize records describing name mangling, calling conventions, weak/linkonce linkage, ifunc resolution, WebAssembly imports/exports, SPIR-V/Vulkan decorations, CodeView allocation metadata, patchable entries, return thunks, and debug-info type preferences.
