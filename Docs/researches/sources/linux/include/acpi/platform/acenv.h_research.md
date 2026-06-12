# Research: sources/linux/include/acpi/platform/acenv.h

## Purpose
Selects ACPICA host, compiler, tool, and operating-system environment configuration. It is the central dispatch header that decides which platform-specific configuration file to include.

## Important APIs/Data Structures
Defines environment constants such as `ACPI_BINARY_SEMAPHORE`, `ACPI_OSL_MUTEX`, debugger threading modes, application/tool feature macros, debug/disassembler settings, and `ACPI_SRC_OS_LF_ONLY`.

## Control Flow
Preprocessor branches detect ACPICA tools, debug builds, libraries, compilers, and target OS macros. GCC includes `acgcc.h`; Linux includes `aclinux.h`; Zephyr includes `aczephyr.h`; unknown environments produce a compile error.

## Dependencies
Relies on compiler and target macros such as `__GNUC__`, `_MSC_VER`, `__linux__`, `__ZEPHYR__`, and tool-specific ACPICA defines.

## Integration Points
Included early by ACPICA headers to establish machine width, library use, debugger availability, OS service prototypes, and compiler features before common types are defined.

## Risks
Wrong environment detection produces incompatible type widths or missing OS-service mappings. Adding a platform requires preserving include order: compiler configuration first, OS configuration second.

## Test/Build Signals
Compile success on Linux, Zephyr, and ACPICA utility targets is the main signal. The explicit `#error Unknown target environment` catches unsupported configurations early.
