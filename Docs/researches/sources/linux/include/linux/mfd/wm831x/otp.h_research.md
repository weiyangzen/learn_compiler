# Research: sources/linux/include/linux/mfd/wm831x/otp.h

## Purpose
This header declares the WM831x OTP support entry points and defines the register fields used to read unique IDs, factory trim values, customer OTP metadata, and DBE check data. It provides the public interface between the WM831x core and the OTP implementation.

## Important APIs/Data Structures
The callable API is `wm831x_otp_init(struct wm831x *wm831x)` and `wm831x_otp_exit(struct wm831x *wm831x)`. The `struct wm831x` type is referenced but not defined in this header, so consumers must include the core definition through the normal MFD path.

The main data definitions are register field macros for Unique ID registers 1-8, Factory OTP ID and Factory OTP 1-5, Customer OTP ID, and DBE check data. Fields include `WM831X_OTP_FACT_ID`, `WM831X_OTP_FACT_FINAL`, DCDC trim fields, `WM831X_CHIP_ID`, oscillator/bandgap trims, child I2C address, charge trim, `WM831X_OTP_AUTO_PROG`, and customer-final state.

## Control Flow
No control flow is implemented here. Expected runtime flow is that the core calls `wm831x_otp_init()` during device setup to expose or consume OTP data, and later calls `wm831x_otp_exit()` during teardown. Register-field macros support read/modify/extract operations in that implementation.

## Dependencies
The file has no direct `#include` dependencies. It depends conceptually on the WM831x core for `struct wm831x`, register access, and lifecycle ownership.

## Integration Points
OTP fields integrate with chip identification, calibration/trim application, customer configuration, and child-device addressing. The OTP interrupt bit is not defined here but appears in the IRQ map, so OTP initialization may coordinate with the broader interrupt subsystem through other headers.

## Risks
The `WM831X_UNIQUE_ID_*` macros are repeated for eight registers with identical names, so they describe the same bit layout rather than unique per-register identifiers. Callers must pair them with the correct register address from the implementation side. OTP fields can affect calibration and chip identity; incorrect masks or shifts can corrupt interpretation of factory data.

## Test/Build Signals
Build signals are successful compilation of WM831x core/OTP code using the prototypes and masks. Runtime confidence comes from stable chip ID reads, valid unique ID extraction across all eight words, and clean init/exit sequencing without register-access errors.
