# Research: sources/llvm-project/lldb/source/Host/android/HostInfoAndroid.cpp

## Purpose

`HostInfoAndroid.cpp` customizes Linux host information for Android. It marks host triples with the Android environment, supplies Android's default shell, resolves shared-library paths using Android search locations, and chooses an Android-appropriate temporary directory.

## Important APIs and Data Structures

- `HostInfoAndroid::ComputeHostArchitectureSupport()` delegates to Linux and sets `llvm::Triple::Android` on valid 32-bit and 64-bit architectures.
- `HostInfoAndroid::GetDefaultShell()` returns `/system/bin/sh`.
- `HostInfoAndroid::ResolveLibraryPath()` resolves absolute paths directly and searches `LD_LIBRARY_PATH` plus default 32-bit or 64-bit library directories for relative module paths.
- `HostInfoAndroid::ComputeTempFileBaseDirectory()` falls back to `/data/local/tmp` when the Linux-derived directory is missing or invalid.

## Control Flow

Architecture support starts from `HostInfoLinux` and patches the triple environment. Library path resolution returns immediately for empty or absolute module paths after filesystem resolution. Relative paths are searched first through `LD_LIBRARY_PATH`, then through `/vendor/lib` and `/system/lib` for 32-bit architectures or `/vendor/lib64` and `/system/lib64` for 64-bit architectures. The first existing candidate is returned.

## Dependencies

The file depends on Linux host-info behavior, LLDB `FileSystem`, `FileSpec`, `ArchSpec`, LLVM `SmallVector`, `StringRef`, and LLVM target triples. It also reads the `LD_LIBRARY_PATH` environment variable.

## Integration Points

This source is added after Linux host sources when `CMAKE_SYSTEM_NAME` is Android. It affects platform default shell selection, target architecture identity, module/library lookup, and temporary file placement for LLDB running on Android or Android-like environments.

## Risks

Android does not guarantee a writable global temp directory, so `/data/local/tmp` is only a practical fallback and may still be unavailable for some users or app sandboxes. Library search is address-size based and asserts on unknown pointer sizes. Environment and default paths may not match newer Android namespace/linker restrictions.

## Test/Build Signals

Build signals include Android host configuration compiling Linux plus Android host-info sources. Runtime signals include triples reporting Android environment, shell launches using `/system/bin/sh`, successful relative library resolution for 32-bit and 64-bit modules, behavior with and without `LD_LIBRARY_PATH`, and temporary file creation under a valid Android writable directory.
