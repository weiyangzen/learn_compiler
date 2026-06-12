# Research: sources/llvm-project/libcxxabi/src/CMakeLists.txt

## Purpose
Builds libc++abi shared/static libraries from runtime sources and applies platform-specific link, export, install, unwinder, and sanitizer behavior.

## Important APIs/Data Structures
Defines `LIBCXXABI_SOURCES`, `LIBCXXABI_HEADERS`, object libraries `cxxabi_shared_objects` and `cxxabi_static_objects`, final libraries `cxxabi_shared` and `cxxabi_static`, meta-target `cxxabi`, and Apple export/reexport helper functions.

## Control Flow
The file selects source files based on new/delete, exceptions, and threading; configures include paths/definitions/libraries; adds `-nostdlib++` or `-nodefaultlibs`; handles Apple sanitizer/CrashReporterClient links; creates shared and static object libraries; links optional LLVM unwinder objects/libraries; configures visibility and sized deallocation; installs selected outputs.

## Dependencies
Depends on libc++ internal headers, cxxabi headers, runtimes libc headers, libunwind targets, compiler-rt builtins, pthread/C/gcc libraries, and platform tools such as the z/OS side-deck renamer.

## Integration Points
Consumes top-level `LIBCXXABI_*` configuration variables. Exposes `cxxabi_shared`, `cxxabi_static`, install targets, and Apple reexport interface for libc++ linkage.

## Risks
Object library reuse and unwinder object inclusion are option-sensitive. Export lists determine ABI visibility. Static hermetic visibility must match whether new/delete definitions are included.

## Test/Build Signals
Build targets, link lines, export-list use, and install components provide direct signals. Link failures usually expose missing runtime libraries or unwinder target mismatches.
