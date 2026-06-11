# Research: sources/llvm-project/clang/lib/Driver/ToolChains/MSVC.h

Source group: `group-004905-ae111566f0a8`
Grouped report: `Docs/researches/groups/group-004905-ae111566f0a8_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/MSVC.h`
- Purpose: declares the Visual Studio linker tool and the `MSVCToolChain`.
- Important symbols:
  - `tools::visualstudio::Linker`
  - `MSVCToolChain` overrides translation, unwind/PIC/debug defaults, include setup, CUDA/HIP/SYCL hooks, offload runtime libs, Windows SDK/UCRT queries, effective triple/version computation, sanitizer support, verbose info, and target options.
  - Path helpers: `getSubDirectoryPath(...)`, `FoundMSVCInstall()`.
  - Private state tracks Windows SDK overrides, VC toolchain path/layout, and lazy CUDA/ROCm/SYCL detectors.
- Dependencies: compilation/tool headers, Windows driver path utilities, lazy detector wrappers.
- Integration role: defines the full driver-facing surface for MSVC/Windows support.
- Risks: a large amount of mutable discovery state lives on the toolchain object; correctness depends on constructor initialization and external SDK layout helpers.
- Study notes: the header is a concise checklist of all Windows-specific extension points this toolchain owns.
