# Research: sources/llvm-project/libc/src/sys/stat/CMakeLists.txt

## Purpose
This CMake file wires the sys/stat libc component into the LLVM libc build by declaring targets/subdirectories such as chmod, fchmodat, fchmod, fstat, lstat, mkdir, mkdirat, stat.

## Important APIs/Data Structures
- CMake targets/directives: add_entrypoint_object(chmod), add_entrypoint_object(fchmodat), add_entrypoint_object(fchmod), add_entrypoint_object(fstat), add_entrypoint_object(lstat), add_entrypoint_object(mkdir), add_entrypoint_object(mkdirat), add_entrypoint_object(stat), add_entrypoint_object(utimensat), add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/${LIBC_TARGET_OS}).

## Control Flow
- Configuration first checks for a target-OS or architecture subdirectory and includes it when present.
- The remaining flow is declarative: each `add_*` block names sources, headers, aliases, and dependency edges consumed by LLVM libc CMake macros.
- Alias entrypoints forward generic targets to `${LIBC_TARGET_OS}` or architecture-specific implementations.

## Dependencies
- No textual includes are present; dependencies are supplied externally by the CMake context or this file is itself the build context.
- CMake dependency labels include: `.${LIBC_TARGET_OS}.chmod`, `.${LIBC_TARGET_OS}.fchmodat`, `.${LIBC_TARGET_OS}.fchmod`, `.${LIBC_TARGET_OS}.fstat`, `.${LIBC_TARGET_OS}.lstat`, `.${LIBC_TARGET_OS}.mkdir`, `.${LIBC_TARGET_OS}.mkdirat`, `.${LIBC_TARGET_OS}.stat`, `.${LIBC_TARGET_OS}.utimensat`.

## Integration Points
- Participates in the LLVM libc target graph for `sys/stat`; downstream entrypoint objects depend on the targets declared here by dotted local names or fully qualified `libc.*` names.
- Uses target variables to select the concrete OS/architecture implementation, so portability depends on matching subdirectory names.

## Risks
- File-status wrappers must preserve struct layout, device-number encoding, timestamp width, and symlink-following semantics.
- Build metadata drift can silently disconnect headers from implementations or select the wrong OS/architecture alias.

## Test/Build Signals
- Positive build signal: CMake can configure the listed target blocks and resolve all `DEPENDS` labels.
- Alias targets should be checked on each supported `${LIBC_TARGET_OS}`/architecture combination because this file may not compile sources directly.

## Source Facts
- Source length: 66 lines.
- File type: `.txt` under `sys/stat`.
- Research scope: this report is based only on the listed source file contents.
