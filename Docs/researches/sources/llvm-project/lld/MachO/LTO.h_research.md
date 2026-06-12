# Research: sources/llvm-project/lld/MachO/LTO.h

## Purpose
`LTO.h` declares the small Mach-O interface for compiling LLVM bitcode inputs into native Mach-O object files during linking. It hides LLVM's `lto::LTO` object behind `BitcodeCompiler` and exposes only add-and-compile operations to the rest of the linker.

## Important APIs/Data Structures
`BitcodeCompiler` has a constructor, `void add(BitcodeFile &f)`, and `std::vector<ObjFile *> compile()`. Private state includes `std::unique_ptr<llvm::lto::LTO> ltoObj`, per-task `SmallString` buffers, cached `MemoryBuffer` objects, optional `raw_fd_ostream` for ThinLTO index output, a `DenseSet<StringRef>` of pending ThinLTO indices, and `hasFiles`.

## Control Flow
The declared lifecycle is simple: construct a compiler after configuration is available, add every non-lazy `BitcodeFile`, then call `compile` once to receive generated `ObjFile` pointers. The implementation may return an empty vector for ThinLTO index-only mode. The class is stateful and not designed for repeated independent compile batches.

## Dependencies
The header depends on lld LLVM aliases, LLVM dense sets, small strings, memory buffers, raw streams, and C++ memory/vector utilities. It forward-declares `llvm::lto::LTO`, `BitcodeFile`, and `ObjFile` to avoid exposing LLVM LTO details in most users.

## Integration Points
The driver/LTO orchestration layer uses this class after bitcode symbols have participated in normal lld symbol resolution. `InputFiles.cpp` creates `BitcodeFile`; `LTO.cpp` consumes it and returns native `ObjFile` instances that continue through ordinary section, relocation, dead-strip, layout, and writing phases.

## Risks
The header stores `StringRef` values in `thinIndices`; callers and implementation must ensure referenced module names outlive the compiler. The output vector contains arena-allocated `ObjFile` pointers, not owning smart pointers. A caller that invokes `compile` before adding files, or multiple times, relies on implementation details rather than an explicit contract.

## Test/Build Signals
Compile tests catch interface drift between the driver and LTO implementation. Behavioral signals come from Mach-O LTO and ThinLTO test suites, especially lazy bitcode extraction and index-only output. No build or tests were run for this research report.
