# Research: sources/llvm-project/clang/tools/clang-offload-bundler/ClangOffloadBundler.cpp

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-offload-bundler/ClangOffloadBundler.cpp`
Purpose: standalone frontend for the `clang::driver::OffloadBundler` API supporting bundle, unbundle, list, compression, and archive validation flows. Important symbols/config: local `cl::opt` declarations populate `OffloadBundlerConfig`; target parsing uses `checkOffloadBundleID`, `OffloadTargetInfo`, conflict detection via `getConflictTargetIDCombination`; execution dispatches to `ListBundleIDsInFile`, `BundleFiles`, `UnbundleFiles`, or `UnbundleArchive`. Dependencies: Clang driver offload bundler API, LLVM archive/object/program support, `llvm-objcopy` discovery for binary bundle creation. Integration role: shared utility used directly and also by other offload tools such as HIP fatbinary assembly paths. Risks/study notes: strict validation around host-target presence except HIP-only cases; deprecated `-inputs`/`-outputs` are still accepted with warnings; target normalization and conflict checks are important for reproducible archive semantics.
