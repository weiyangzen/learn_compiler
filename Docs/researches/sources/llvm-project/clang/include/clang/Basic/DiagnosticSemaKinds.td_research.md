# Research: sources/llvm-project/clang/include/clang/Basic/DiagnosticSemaKinds.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/include/clang/Basic/DiagnosticSemaKinds.td`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/Basic/DiagnosticSemaKinds.td/chunk-9beef863a6aa-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/Basic/DiagnosticSemaKinds.td/chunk-9beef863a6aa-00002-of-00003_research.md` |
| 3 | 524288-741423 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/Basic/DiagnosticSemaKinds.td/chunk-9beef863a6aa-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9beef863a6aa-00001-of-00003`

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticSemaKinds.td`

This chunk is a TableGen source defining Clang semantic-analysis diagnostics. It is declarative, not executable C++: each `def`/`defm` creates a diagnostic ID consumed by Sema and generated into Clang diagnostic tables. The visible scope sets `Component = "Sema"` and mostly `CategoryName = "Semantic Issue"`, with a nested `"Cocoa API Issue"` category.

Important symbols/configuration include diagnostic classes such as `Error`, `Warning`, `ExtWarn`, `Extension`, `Note`, `TextSubstitution`, and compatibility multiclasses like `CXX11Compat`, `CXX14Compat`, `CXX17Compat`, `CXX20Compat`, `CXX23Compat`, `CXX26Compat`, and `CXXCompat`. Diagnostics are assigned warning groups with `InGroup<...>`, default behavior with `DefaultIgnore` / `DefaultError`, semantic tags like `AccessControl`, `SFINAEFailure`, `NoSFINAE`, `SuppressInSystemMacro`, and compatibility metadata such as `LegacyStableIds`.

The file covers a very broad Sema surface: constant expressions, VLAs, designated initializers, declarations, structured bindings, using declarations, Objective-C interfaces/properties/methods, static assertions, type traits explanations, friends, abstract classes, exception specifications, access checking, member lookup, class members, constructors/destructors, initialization, `auto`/deduced return/CTAD, concepts, attributes, availability, thread-safety analysis, consumed analysis, implicit conversions, casts, target attributes, ABI-relevant calling conventions, DLL import/export, pointer authentication, AArch64 SVE/SME, RISC-V RVV, Swift ABI attributes, TLS model, sections, alignment, pragma pack/visibility/loop/attribute handling, and `main` validation.

Dependencies are mostly TableGen definitions and diagnostic groups declared elsewhere. The visible file references many external groups and helpers, including `ForLoopAnalysis`, `AbsoluteValue`, `CXXPre20Compat`, `ImplicitFunctionDeclare`, `IgnoredAttributes`, `ThreadSafetyAnalysis`, `Availability`, `FormatOverflow`, `FortifySource`, `Section`, `AArch64SMEAttributes`, and many more. Message formatting depends on Clang diagnostic-format operators such as `%select`, `%plural`, `%ordinal`, `%diff`, `%q`, `%sub`, `%enum_select`, `%objcinstance`, and `%objcclass`.

Its integration role is central: Sema implementation code emits these diagnostics by symbolic ID, while Clang’s TableGen build generates enum values, mapping tables, warning-group behavior, default severity, and text formatting metadata. Shared `TextSubstitution` definitions such as `select_special_member_kind`, `select_tag_type_kind`, `subst_format_overflow`, and `subst_user_defined_msg` reduce duplication across related diagnostics.

ABI/binary-tooling-relevant diagnostics are visible throughout: `#pragma pack`, alignment limits, section/code segment conflicts, `dllimport`/`dllexport`, calling convention mismatches, Swift ABI parameter attributes, pointer authentication, TLS model, visibility, AArch64 SME/SVE state and vector-length rules, RISC-V RVV vector sizing, MS ABI enum bit-field defaults, and exception-specification mangling compatibility.

Risks when editing are high because small declarative changes can alter compiler behavior, warning defaults, SFINAE outcomes, ABI diagnostics, test expectations, and downstream tooling that matches diagnostic text. Placeholder ordering must match emitter arguments exactly. Reusing `.Summary` ties diagnostics together intentionally but can also propagate wording changes unexpectedly. Changing `InGroup`, `DefaultError`, or `DefaultIgnore` affects command-line warning behavior. Adding/removing diagnostics may affect generated diagnostic IDs unless the surrounding diagnostic system preserves stability elsewhere.

Study notes: read this file as the public vocabulary of Clang Sema errors and warnings. The diagnostic name prefix usually encodes severity and domain: `err_`, `warn_`, `ext_`, and `note_`. The visible chunk ends mid-definition at `note_default_argument_declared_here`, so later default-argument diagnostics and any subsequent file content are not available in this prompt.

### Chunk 2: `chunk-9beef863a6aa-00002-of-00003`

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticSemaKinds.td`

Partial TableGen view of Clang Sema diagnostics. This chunk defines diagnostic IDs, severities, warning groups, categories, substitutions, and SFINAE/deferral behavior for a large span of semantic analysis: overload resolution, templates, declarations/redeclarations, type checking, ARC/Objective-C, inline asm, CUDA/HIP, atomics, casts, lambdas, and C/C++ compatibility diagnostics.

Purpose: provide declarative diagnostic metadata consumed by Clang’s diagnostic TableGen pipeline. Each `def` names a diagnostic symbol used by Sema implementation code, maps it to an `Error`, `Warning`, `ExtWarn`, `Extension`, `Note`, or `TextSubstitution`, and configures emission behavior via traits like `InGroup`, `DefaultError`, `DefaultIgnore`, `SFINAEFailure`, `NoSFINAE`, `DefaultFatal`, `Deferrable`, `ShowInSystemHeader`, `AccessControl`, and `CategoryName`.

Important symbols and configuration:
- Overload diagnostics are grouped under `let Deferrable = 1`, including `err_ovl_no_viable_function_in_call`, `err_ovl_ambiguous_call`, `err_ovl_deleted_call`, and many `note_ovl_candidate_*` notes. These use `select_ovl_candidate_kind` as a reusable `TextSubstitution`.
- Template diagnostics cover parameter shadowing, non-type template parameter validity, argument arity/kind, specialization, partial specialization, instantiation backtraces, explicit instantiation, dependent lookup, parameter packs, fold expressions, and concepts/constraints.
- Declaration and type diagnostics include redefinition, linkage mismatch, ABI tag handling, tentative definitions, tag mismatches, enum limits, flexible arrays, counted/sized bounds attributes, incomplete/sizeless types, bit-fields, and initializer validation.
- ARC and Objective-C diagnostics use nested `CategoryName` blocks such as `"ARC Semantic Issue"`, `"ARC Weak References"`, `"ARC Restrictions"`, `"ARC Retain Cycle"`, `"ARC and @properties"`, and `"ARC Casting Rules"`.
- Expression/type-check diagnostics cover pointer arithmetic, casts, conditional expressions, assignments/conversions, lvalue/modifiability checks, calls, atomics, CUDA/HIP target restrictions, varargs, unused values, RTTI, `new`/`delete`, exceptions, lambdas, `operator->`, and pseudo-destructors.
- Inline assembly diagnostics live under `"Inline Assembly Issue"` and validate constraints, operands, register names/sizes, duplicate operand names, clobber conflicts, and asm labels.
- ABI/binary-tooling-relevant diagnostics appear around `abi_tag`, Microsoft ABI tag mismatch warnings, calling convention casts, bit-field packing under MS ABI, aligned allocation availability, RTTI-disabled behavior, and CUDA/NVPTX/HIP restrictions.

Dependencies are TableGen diagnostic classes and groups defined elsewhere, such as `Error`, `Warning`, `ExtWarn`, `Extension`, `Note`, `InGroup`, `DiagGroup`, and named warning groups like `CXX20`, `MicrosoftTemplate`, `DeprecatedDeclarations`, `PointerArith`, `ObjCPropertyImpl`, `NonPODVarargs`, and many others. The chunk also depends on enum-formatting hooks such as `%enum_select<...>` and diagnostic formatting operators like `%select`, `%plural`, `%diff`, `%ordinal`, `%sub`, `%q`, and Objective-C-specific `%objcclass` / `%objcinstance`.

Integration role: this file is the semantic diagnostic contract between Clang Sema implementation and generated diagnostic IDs. Sema code emits these symbols; TableGen generates the backing enum/table data used by diagnostics, warning group controls, default severity mapping, category labeling, and message formatting.

Risks:
- Format-string parameter indexes are brittle. Changing `%0`, `%select`, `%diff`, or enum-select layouts requires matching all Sema emission sites.
- Reusing `.Summary` ties diagnostics together; editing one message can unintentionally alter another warning/error.
- Warning group/default severity changes affect command-line compatibility and test expectations.
- `SFINAEFailure`, `NoSFINAE`, `Deferrable`, and `DefaultFatal` alter semantic behavior, not just wording.
- ABI and target-specific diagnostics should be changed cautiously because they document observable cross-target behavior and compatibility modes.

Study notes: read these definitions alongside the Sema call sites that emit `diag::...` IDs. Pay special attention to reusable substitutions (`select_ovl_candidate_kind`, `select_arith_conv_kind`, `subst_int_range`) and warning groups, because they explain how one diagnostic template serves many semantic contexts. This chunk is mostly declarative, but it encodes user-facing compiler behavior and compatibility policy.

### Chunk 3: `chunk-9beef863a6aa-00003-of-00003`

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticSemaKinds.td`

**Purpose:** This chunk defines a large portion of Clang Sema diagnostics in TableGen form. It maps semantic-analysis conditions to diagnostic IDs, severity classes (`Error`, `Warning`, `ExtWarn`, `Extension`, `Note`), messages, diagnostic groups, default severities, and category scopes.

**Important symbols/configuration:** The file uses many `def` entries such as `err_*`, `warn_*`, `ext_*`, and `note_*`. Visible categories include `"API Notes Issue"`, `"OpenMP Issue"`, `"Related Result Type Issue"`, `"Modules Issue"`, `"Coroutines Issue"`, `"Documentation Issue"`, `"Nullability Issue"`, and `"Generics Issue"`. Diagnostics are grouped with `InGroup<...>` and sometimes controlled by `DefaultIgnore`, `DefaultError`, `DefaultFatal`, or `AccessControl`. Text formatting relies heavily on Clang diagnostic substitutions: `%select`, `%plural`, `%ordinal`, `%sub`, `%diff`, and `%enum_select`.

**Covered semantic areas:** This chunk spans C++ class initialization, anonymous structs/unions, local classes, inheritance, operator overloading, allocation/deallocation functions, literal/conversion operators, defaulted functions, defaulted comparisons, array bounds, format-string checking, lifetime and dangling-reference analysis, tautological comparisons, type safety attributes, `_Generic`, Blocks, statements, varargs, returns, vector/builtin validation, OpenCL, function effects, OpenMP, modules, coroutines, nullability, Objective-C generics, function multiversioning, matrix builtins, SYCL, CUDA/HLSL, unsafe buffer usage, WebAssembly reference/table types, OpenACC, AMDGCN, RISC-V, SPIR-V, and related target-specific diagnostics.

**Dependencies:** This is not ordinary C++ implementation code; it depends on Clang’s TableGen diagnostic schema and on diagnostic groups/types defined elsewhere, such as `Format`, `ArrayBounds`, `OpenMPClauses`, `FunctionEffects`, `UnsafeBufferUsage`, `SourceUsesOpenACC`, and many target/language feature groups. Several diagnostics reference substitutions or enum selectors whose definitions are outside this chunk, for example `select_special_member_kind`, `InvalidSKEPReason`, `OACCReductionTy`, and `NotAllowedBlockVarReason`.

**Integration role:** These definitions are consumed by Clang’s diagnostic-generation pipeline to produce diagnostic IDs used by Sema and related semantic checkers. The names form the ABI-like internal contract between semantic analysis code and generated diagnostic tables: C++ source files elsewhere will emit diagnostics by referring to these IDs.

**Risks:** Message wording changes can affect tests that match diagnostics exactly. Changing severity, diagnostic group, or default behavior can alter compiler compatibility and warning policy. Adding or modifying substitution slots must stay synchronized with callers that pass diagnostic arguments. Target-specific diagnostics are especially sensitive because they encode language, ABI, architecture, and feature-gating behavior.

**Study notes:** Read this file as declarative compiler UX infrastructure. The diagnostic name usually identifies the semantic check, while `InGroup` controls user-facing warning flags. Notes commonly pair with errors/warnings to explain source locations or fixes. For implementation tracing, search for a diagnostic ID such as `err_omp_loop_not_canonical_init` or `warn_unsafe_buffer_operation` in Sema source files to find the semantic check that emits it.
