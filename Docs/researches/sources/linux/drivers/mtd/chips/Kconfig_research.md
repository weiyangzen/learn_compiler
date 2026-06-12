# Research: sources/linux/drivers/mtd/chips/Kconfig

## Purpose

`drivers/mtd/chips/Kconfig` defines configuration for RAM, ROM, absent, CFI, JEDEC, and CFI command-set chip drivers. It controls generic CFI probing, optional geometry/endianness specialization, OTP support, Intel/Sharp and AMD/Fujitsu command sets, ST advanced architecture support, and XIP-aware MTD behavior.

## Important APIs and Data Structures

- The menu is `RAM/ROM/Flash chip drivers` and is visible when `MTD != n`.
- Probe infrastructure symbols include `MTD_CFI`, `MTD_JEDECPROBE`, `MTD_GEN_PROBE`, and `MTD_CFI_UTIL`.
- Advanced CFI symbols include `MTD_CFI_ADV_OPTIONS`, the command/query byte-swap choice, `MTD_CFI_GEOMETRY`, bank-width choices, and interleave choices.
- `MTD_OTP` enables protection-register/OTP APIs for selected CFI command-set drivers.
- Command-set symbols include `MTD_CFI_INTELEXT` for CFI command set 0001, `MTD_CFI_AMDSTD` for command set 0002, and `MTD_CFI_STAA` for command set 0020.
- Simple mapping-backed chip types are `MTD_RAM`, `MTD_ROM`, and `MTD_ABSENT`.
- `MTD_XIP` enables execute-in-place aware MTD handling on supported non-SMP architectures.

## Control Flow

The menu first offers generic CFI and JEDEC probing. If advanced options are enabled, users can choose command/query byte swapping and restrict supported CFI geometries. Geometry choices select default bank widths and chip interleaves, allowing smaller builds when hardware layout is known.

Command-set options depend on `MTD_GEN_PROBE` and select `MTD_CFI_UTIL`, which provides shared helpers used by the CFI command-set C files. OTP support is gated behind advanced options because it exposes one-time programmable protection registers. XIP support is available only for non-SMP systems with Intel or AMD CFI command-set support and architecture support.

## Dependencies

The file depends on the parent `MTD` symbol and on architecture symbols such as `ARCH_IXP4XX`, `CPU_BIG_ENDIAN`, `HAS_IOMEM`, `ARCH_MTD_XIP`, and `XIP_KERNEL`. The command-set driver source files depend on `MTD_CFI_UTIL`, `MTD_GEN_PROBE`, and geometry symbols generated here.

## Integration Points

- `drivers/mtd/chips/Makefile` maps these symbols to objects such as `cfi_probe.o`, `jedec_probe.o`, `cfi_cmdset_0001.o`, and `cfi_cmdset_0002.o`.
- CFI map drivers and generic probing use `MTD_CFI` or `MTD_JEDECPROBE` to discover chips and dispatch to command-set drivers.
- OTP symbols enable additional MTD operation pointers in command-set implementations.
- XIP symbols alter low-level read/write/erase waiting paths in the CFI command-set C files.

## Risks

- Advanced geometry restriction can reduce code size but can also make valid hardware layouts unsupported if bank width or interleave is configured incorrectly.
- Command/query byte-swapping must match board wiring; a wrong swap choice can prevent probe or cause incorrect command writes.
- `MTD_OTP` exposes irreversible one-time-programmable operations and is explicitly warned as dangerous.
- `MTD_XIP` is restricted because flash state transitions can block instruction fetch and interrupt handling; incorrect use risks hard hangs.
- `MTD_ABSENT` intentionally creates placeholder devices returning `-ENODEV`, which can be surprising if enabled as a fallback.

## Test and Build Signals

- Kconfig tests should verify command-set choices select `MTD_CFI_UTIL` and require `MTD_GEN_PROBE`.
- Geometry-only builds should compile only selected bank widths/interleaves and still probe matching hardware.
- `CONFIG_MTD_OTP=y` should expose OTP MTD callbacks in command-set drivers that implement them.
- `CONFIG_MTD_XIP=y` should compile XIP-specific paths only on supported architectures and fail visibility checks on unsupported SMP or architecture combinations.
