# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/curs907a.c

## Purpose
This file provides 907a-class cursor construction by reusing 507a cursor immediate methods with a different interlock bit layout.

## Important APIs/Data Structures
- `curs907a_new()` delegates to `curs507a_new_()` with the `curs507a` immediate function table.
- The interlock data uses `0x00000001 << (head * 4)` for the 907a class generation.

## Control Flow
Construction is the only logic. When selected by cursor class dispatch, it creates the cursor plane and immediate object through the shared 507a constructor while passing the 907a object class and interlock encoding.

## Dependencies
It depends on `curs.h` and the shared `curs507a` function table exported from `curs507a.c`.

## Integration Points
`nv50_curs_new()` selects this for GF110 and GK104 cursor classes. The resulting plane uses the same validation and point/update behavior as 507a.

## Risks
The implementation assumes cursor method encodings remain compatible with 507a and only interlock spacing changes. If 907a requires different methods, this reuse would be insufficient.

## Test/Build Signals
Signals include cursor plane allocation on 907a-class hardware and correct cursor movement/update interlock behavior on heads beyond zero.
