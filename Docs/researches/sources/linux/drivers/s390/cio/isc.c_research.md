# Research: sources/linux/drivers/s390/cio/isc.c

## Purpose
`isc.c` manages reference-counted registration of s390 I/O interruption subclasses. It enables the ISC mask in control register 6 on first registration and disables it after the final unregister.

## Important APIs and Data Structures
- Exports `isc_register(unsigned int isc)` and `isc_unregister(unsigned int isc)`.
- Uses `isc_refs[MAX_ISC + 1]` protected by `isc_ref_lock`.
- Uses `system_ctl_set_bit(6, 31 - isc)` and `system_ctl_clear_bit(6, 31 - isc)`.

## Control Flow
- Register validates the ISC, takes the spinlock, enables the control-register bit if the reference count is zero, increments the count, and unlocks.
- Unregister validates that a matching reference exists, clears the control-register bit when dropping the last reference, decrements, and unlocks.

## Dependencies
- Depends on `<asm/isc.h>` for `MAX_ISC` and on s390 control-register bit helpers.
- Uses Linux spinlocks and exported symbol infrastructure.

## Integration Points
- EADM registers `EADM_SCH_ISC`; QDIO thin interrupts register through adapter interrupt setup with `QDIO_AIRQ_ISC`.
- Any driver needing an I/O interruption subclass can share the ISC safely through reference counting.

## Risks
- Functions must not be called from interrupt context per comments, despite using a spinlock.
- Misbalanced unregister triggers WARN and leaves state unchanged; repeated misuse can leave masks enabled or disabled unexpectedly.
- No overflow guard exists for extremely repeated registration.

## Test/Build Signals
- Build checks are straightforward for s390 control-register helpers.
- Runtime tests should register/unregister the same ISC multiple times, validate only first/last calls toggle the mask, and verify WARN paths for out-of-range or unbalanced unregister.
