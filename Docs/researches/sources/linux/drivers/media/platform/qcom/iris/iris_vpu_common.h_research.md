# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vpu_common.h

## Purpose
This header declares the Iris VPU operations table and common VPU lifecycle APIs. It is the interface between Iris platform data and the common VPU control implementation.

## Important APIs/Data Structures
`struct vpu_ops` contains hooks for controller and hardware power on/off, boot register programming, frequency calculation, and genpd hardware-mode switching. The file declares operation tables for `iris_vpu2_ops`, `iris_vpu3_ops`, `iris_vpu33_ops`, `iris_vpu35_ops`, and `iris_vpu4x_ops`, plus common functions such as `iris_vpu_power_on()`, `iris_vpu_power_off()`, `iris_vpu_boot_firmware()`, and `iris_vpu3x_vpu4x_calculate_frequency()`.

## Control Flow
No executable control flow lives in this header. Runtime dispatch happens when platform data chooses a `vpu_ops` instance and common code calls through those hooks.

## Dependencies
The header forward-declares `struct iris_core` and relies on `struct iris_inst`, `size_t`, and `u64` being available to translation units that include it.

## Integration Points
Iris platform descriptors bind SoC variants to one of the declared operation tables. HFI boot, runtime PM, and media instance frequency voting reach the hardware implementation through this interface.

## Risks
The ops table has no compile-time enforcement that every platform initializes all required hooks. Optional hooks such as `program_bootup_registers` must be guarded by callers. Signature changes here affect every Iris platform variant.

## Test/Build Signals
Build signals include unresolved extern operation tables or type errors in platform data. Runtime signals include null function pointer crashes, failed power sequencing, incorrect frequency votes, or missing boot-register programming on newer hardware.
