# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/FreeBSD-Kernel/DynamicLoaderFreeBSDKernel.h

## Purpose
This header declares LLDB's FreeBSD kernel dynamic-loader plugin. It is responsible for identifying a FreeBSD kernel image, loading the kernel module and kernel loadable modules into LLDB's target, and tracking the kernel linker file list.

## Important APIs/data structures
`DynamicLoaderFreeBSDKernel` derives from `lldb_private::DynamicLoader` and exposes plugin registration (`Initialize`, `Terminate`, `CreateInstance`, `DebuggerInit`), discovery (`FindFreeBSDKernel`, `FindKernelAtLoadAddress`, `CheckForKernelImageAtAddress`, `ReadELFHeader`), attach/launch hooks, trampoline stepping, and `CanLoadImage`.

`KModImageInfo` represents a FreeBSD kernel or kmod image. It stores the load address, UUID, file and memory modules, name, path, stop ID, and kernel flag. It can read a module from target memory and load images either by memory module relocation or by file load address.

The plugin state tracks the process, linker file list structure address, linker file head address, kernel load address, kernel image info, current linker file list, a recursive mutex, and a map from kld name to UUID.

## Control flow
The plugin is created after architecture/strata checks and a successful ELF kernel probe. Attach/launch call `PrivateInitialize`, then `Update`, which loads the kernel, reads `linker_files`, parses kmods, and attempts notification breakpoint setup.

Kmod enumeration starts by reading the `linker_files` head pointer, then walking list nodes using offsets provided by kernel symbols such as `kld_off_address`, `kld_off_next`, `kld_off_filename`, and `kld_off_pathname`.

## Dependencies
The file depends on LLDB `DynamicLoader`, `Process`, `FileSpec`, and `UUID` APIs, plus LLVM ELF definitions. Standard library dependencies include strings, vectors, mutexes, and an unordered map used for kld name to UUID caching.

## Integration points
The class integrates with LLDB's plugin manager, target module list, process memory readers, ELF object support, operating-system plugin loading, and module load/unload notifications. It depends on FreeBSD kernel symbols to find list offsets.

## Risks
The plugin depends on exact kernel symbol names and struct offsets exported by the target kernel. If those symbols are absent or inconsistent with memory layout, kmod enumeration fails. The notification breakpoint is declared but not implemented in this header's paired source, so live kldload/kldunload tracking may require explicit refresh behavior elsewhere.

## Test/build signals
Build signals are successful compilation with the FreeBSD kernel implementation and ELF object plugin. Runtime signals include valid kernel ELF detection, target architecture adjustment from ELF e_machine, successful `linker_files` symbol resolution, non-empty kmod enumeration, and expected `ModulesDidLoad`/`ModulesDidUnload` calls.
