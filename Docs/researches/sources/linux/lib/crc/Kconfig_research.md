# Research: sources/linux/lib/crc/Kconfig

## Purpose
Defines the configuration surface for the kernel CRC library, including individual CRC algorithms, optional architecture accelerators, KUnit coverage, and benchmark enablement.

## Important APIs/Data Structures
Important symbols are `CRC4`, `CRC7`, `CRC8`, `CRC16`, `CRC_CCITT`, `CRC_ITU_T`, `CRC_T10DIF`, `CRC_T10DIF_ARCH`, `CRC32`, `CRC32_ARCH`, `CRC64`, `CRC64_ARCH`, `CRC_OPTIMIZATIONS`, `CRC_KUNIT_TEST`, `CRC_ENABLE_ALL_FOR_KUNIT`, and `CRC_BENCHMARK`.

## Control Flow
Users or dependent modules select the base CRC tristate. When `CRC_OPTIMIZATIONS` is enabled and the architecture dependency matches, the boolean arch option defaults on and lets the Makefile add arch objects and include arch headers. KUnit options select or depend on the CRC variants that the test suite can exercise.

## Dependencies
Depends on architecture symbols such as ARM, ARM64, PPC64, RISCV Zbc, S390, SPARC64, X86, 64BIT, MIPS R6, and `KERNEL_MODE_NEON`; also depends on `KUNIT` for tests and excludes UML for optimized implementations.

## Integration Points
Feeds `lib/crc/Makefile`, module selection, and the `*-main.c` dispatch headers. It is the central policy point for whether generic table CRC code or architecture-specific paths are built.

## Risks
Default-on architecture optimizations must match real object and header availability. Enabling KUnit without the requested CRC variants would produce missing coverage, so `CRC_ENABLE_ALL_FOR_KUNIT` explicitly selects the tested algorithms. Disabling `CRC_OPTIMIZATIONS` trades code size for potentially large performance regressions.

## Test/Build Signals
Build signals are `.config` selections producing the expected objects. Test signals are `CONFIG_CRC_KUNIT_TEST` suite availability and optional benchmark cases when `CONFIG_CRC_BENCHMARK` is enabled.
