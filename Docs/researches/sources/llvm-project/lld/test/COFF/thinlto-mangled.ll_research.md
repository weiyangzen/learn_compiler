# Research: sources/llvm-project/lld/test/COFF/thinlto-mangled.ll

## Purpose
Regression test that ThinLTO can link modules containing MSVC-mangled available-externally symbols. The IR includes a decorated C++ virtual member-style name that stresses COFF symbol naming rather than ordinary C identifiers.

## Important APIs/Data Structures
`opt -thinlto-bc`, `lld-link`, MSVC target triple, LLVM IR symbol names with `\01`, available-externally definitions, and a decorated C++ member symbol beginning with `?x@bar@@`.

## Control Flow
The test creates a temporary directory, compiles this module and `Inputs/thinlto-mangled-qux.ll` to ThinLTO bitcode, then links them into an executable with `main` as the entry. No output checking is needed beyond successful link completion because the regression was a link-time symbol handling failure.

## Dependencies
Depends on ThinLTO symbol resolution, MSVC mangled-name handling, available-externally definition treatment, and COFF name preservation through the bitcode summary.

## Integration Points
Covers LTO symbol-table compatibility with COFF/MSVC decorated names. It is relevant to C++ programs where virtual functions, COMDATs, and available-externally definitions can carry names that need exact byte-preserving handling.

## Risks
Mangled names with leading control characters or C++ decorations can be mishandled by summary resolution and cause link failures. An overzealous name normalizer could also make two distinct COFF symbols appear equivalent.

## Test/Build Signals
Successful `lld-link -entry:main` is the signal. Any unresolved or duplicate-symbol diagnostic would indicate a failure in ThinLTO's handling of decorated names.
