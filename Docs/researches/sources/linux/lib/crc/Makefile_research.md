# Research: sources/linux/lib/crc/Makefile

## Purpose
Builds the CRC library objects, selects architecture accelerator objects, generates CRC lookup-table headers at build time, and descends into the CRC KUnit test directory.

## Important APIs/Data Structures
Key build variables include `crc-t10dif-y`, `crc32-y`, `crc64-y`, architecture-conditional object additions, `hostprogs := gen_crc32table gen_crc64table`, generated headers `crc32table.h` and `crc64table.h`, and per-object CFLAGS that add `$(SRCARCH)` include directories.

## Control Flow
Base Kconfig symbols add simple CRC objects. For T10DIF, CRC32, and CRC64, the main object is always included and architecture objects are appended only when the corresponding `*_ARCH` option is `y`. The host generators run before `crc32-main.o` and `crc64-main.o`, creating table headers consumed by generic implementations.

## Dependencies
Depends on Kbuild, host C compilation, architecture subdirectories, generated headers, `CC_FLAGS_FPU` for arm64 NEON CRC64 code, and Kconfig symbols from `Kconfig`.

## Integration Points
Connects generic dispatch files to `$(SRCARCH)/crc32.h`, `crc-t10dif.h`, or `crc64.h` by adding the source-architecture directory to include paths. Also integrates `lib/crc/tests` unconditionally into the directory traversal so test objects can be selected there.

## Risks
Missing architecture object entries or include flags break optimized builds. The arm64 CRC64 object intentionally removes no-FPU flags and adds FPU flags; incorrect flags can make SIMD code fail to compile or violate kernel FPU rules. Generated header dependencies must be present before compiling the main objects.

## Test/Build Signals
Build signals include generated `crc32table.h` and `crc64table.h`, expected `crc-t10dif.o`, `crc32.o`, and `crc64.o` composition under arch configs, and `crc_kunit.o` appearing only when its test config is enabled.
