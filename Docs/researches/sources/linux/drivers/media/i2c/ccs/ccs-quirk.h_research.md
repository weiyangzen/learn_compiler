# Research: sources/linux/drivers/media/i2c/ccs/ccs-quirk.h

## Purpose

`ccs-quirk.h` defines the quirk interface used to isolate sensor-specific deviations from the generic CCS driver. It declares callback slots, quirk flags, helper macros, compact 8-bit register-write descriptors, and the exported known quirk objects.

## Important APIs/Data Structures

- `struct ccs_quirk` contains callbacks for `limits`, `post_poweron`, `pre_streamon`, `post_streamoff`, `pll_flags`, `init`, and `reg_access`, plus a flags word.
- `CCS_QUIRK_FLAG_8BIT_READ_ONLY` marks sensors requiring 8-bit-only read behavior.
- `struct ccs_reg_8` stores a 16-bit register and 8-bit value for quirk register tables.
- `CCS_MK_QUIRK_REG_8()` constructs `struct ccs_reg_8` entries.
- `ccs_call_quirk(sensor, callback, ...)` safely invokes an optional quirk callback.
- `ccs_needs_quirk(sensor, flag)` tests quirk flags.
- Extern declarations expose the JT8EV1, IMX125ES, JT8EW9, and TCM8500MD quirk descriptors.

## Control Flow

This header has no executable flow. The macros define conditional dispatch used by `ccs-core.c` and `ccs-reg-access.c`: if a module has no quirk or no matching callback, the call returns zero and generic behavior continues.

## Dependencies

- Forward-declares `struct ccs_sensor`.
- Implemented by `ccs-quirk.c`.
- Included by `ccs.h`, making quirk support available throughout the CCS driver subset.

## Integration Points

- Module identification in `ccs-core.c` attaches a quirk pointer to `sensor->minfo.quirk`.
- `ccs_call_quirk()` is used in limit patching, power-on, stream transitions, and late initialization.
- `ccs-reg-access.c` uses the `reg_access` callback and flags to alter reads/writes.
- Quirk descriptors are assigned in `ccs_module_idents[]`.

## Risks

- `ccs_call_quirk()` treats missing callbacks as success, so absent hooks are silent by design.
- Callback signatures directly expose mutable register and value pointers in `reg_access`; buggy quirks can redirect or suppress hardware access.
- The `pll_flags` callback is declared but not used in the inspected implementation, which may be legacy or planned API surface.
- Quirk behavior depends on correct module identification before generic driver setup proceeds.

## Test/Build Signals

- Build signal is successful compilation of all quirk descriptor references and macro call sites.
- Runtime signal is that known sensors attach the expected quirk pointer and generic sensors continue with null-quirk behavior.
- Register-access tests should verify `-ENOIOCTLCMD` suppression semantics and 8-bit-read-only behavior when flags are present.
