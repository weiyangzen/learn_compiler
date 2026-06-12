# Research: sources/linux/drivers/video/fbdev/sis/vgatypes.h

## Purpose
`vgatypes.h` provides small shared type definitions for the SiS universal mode-switching code. In this subset, it mainly defines the I/O address type, the `__iomem` annotation macro used by shared structures, and the canonical `SIS_CHIP_TYPE` enumeration for SiS/XGI chip generations.

## Important APIs and Data Structures
- `SISIOADDRESS` is typedefed as `unsigned long` and represents port/MMIO register address values stored in the shared mode-setting structures.
- `SISIOMEMTYPE` is first defined empty, then redefined to `__iomem` after including `<linux/types.h>`. This lets fields such as `unsigned char SISIOMEMTYPE *VideoMemoryAddress` in `struct SiS_Private` carry sparse/kernel I/O memory annotations.
- `enum _SIS_CHIP_TYPE` / `SIS_CHIP_TYPE` lists supported and legacy chip identifiers: older SiS VGA generations, 300-series devices, 315/330/340 and integrated derivatives, and XGI 20/21/40 devices, ending at `MAX_SIS_CHIP`.

## Control Flow
- This header has no executable control flow. Its definitions are consumed at compile time by `vstruct.h` and driver code that stores chip type and register-address metadata.
- The macro sequence around `SISIOMEMTYPE` ensures the code can refer to an annotation-like token in structure definitions without hard-coding `__iomem` before Linux types are included.

## Dependencies
- Includes `<linux/types.h>` specifically to make `__iomem` available.
- Has an include guard `_VGATYPES_H_`.
- `vstruct.h` includes this header before defining `struct SiS_Private`.

## Integration Points
- `struct SiS_Private` stores `ChipType` values aligned with this chip enumeration and stores many register ports as `SISIOADDRESS`.
- `sis_main.c` copies the probed logical chip into `ivideo->SiS_Pr.ChipType`, then backend routines can use the shared enum values to select chip-family behavior.
- The XGI entries distinguish `XGI_20`, `XGI_21`, and `XGI_40`; `sis_main.c` can detect a real Z9-like `XGI_21` while starting from a PCI-table XGI 20 entry.

## Risks
- Numeric enum values are part of shared driver assumptions. Several values are explicit, such as `SIS_660 = 35`, `SIS_340 = 55`, and `XGI_20 = 75`; changing them could break table comparisons or backend logic.
- `SISIOADDRESS` being `unsigned long` assumes it is large enough for the address-like register values on supported architectures.
- The macro redefinition of `SISIOMEMTYPE` is unusual; accidental reuse around other includes could produce confusing annotation behavior.
- `struct SiS_Private` stores `ChipType` as an `unsigned char`, so enum values must stay within that storage range.

## Test/Build Signals
- The primary build signal is successful compilation of files that include `vstruct.h`, because malformed `SISIOMEMTYPE`, `SISIOADDRESS`, or enum definitions would fail structure declarations or assignments.
- Sparse or similar kernel annotation checks should recognize `VideoMemoryAddress` as an I/O memory pointer because `SISIOMEMTYPE` resolves to `__iomem`.
- No runtime tests or executable paths are present in this file.
