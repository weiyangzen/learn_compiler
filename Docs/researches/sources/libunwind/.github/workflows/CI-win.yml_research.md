# Research: sources/libunwind/.github/workflows/CI-win.yml

## Purpose
This workflow validates the Windows/Visual Studio remote-unwind build path. It ensures the CMake-based MSVC configuration can compile selected Linux target variants from Windows runners.

## Important APIs/Data Structures
- Single job: `build-windows`.
- Matrix `config` entries choose `toolchain`, generator `arch`, runner `server`, and target triple via `TARGET`.
- Build commands: `cmake -G ... -A ... -S . -B ...` and `cmake --build`.

## Control Flow
- The job runs on Windows Server 2022 images.
- For each target tuple, it checks out the repository, exports `TARGET`, configures CMake into a target-specific build directory, and builds it.
- There is no explicit test phase; the workflow is compile-only.

## Dependencies
- GitHub-hosted Windows runners, Visual Studio 2022 generators, and the repo’s `CMakeLists.txt`.
- Depends on the remote compatibility headers and fake C11 shims configured by the Windows CMake path.

## Integration Points
- Directly exercises `sources/libunwind/CMakeLists.txt` and its `UNW_REMOTE_ONLY` model.
- Acts as the build signal for `include/remote/*` headers and Windows-only remote abstractions.

## Risks
- Compile-only CI can miss runtime or interoperability bugs in remote unwinding.
- Matrix coverage is narrow and excludes several architectures present in the autotools path.
- Success depends on CMake and MSVC-specific assumptions that are separate from the Unix/autotools build.

## Test/Build Signals
- The only built-in signal is successful CMake configure and compile per matrix entry.
- Failures localize quickly because each build directory is separated by architecture and target triple.
