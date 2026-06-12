# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_types.h

## Purpose
`odm_types.h` provides ODM base types, endian selection, adapter-to-ODM access, and table-reader helper macros for the RTL8723BS ODM code.

## Important APIs/Data Structures
- `GET_ODM(adapter)` returns a pointer to `GET_HAL_DATA(adapter)->odmpriv`.
- `enum hal_status` defines `HAL_STATUS_SUCCESS` and `HAL_STATUS_FAILURE`.
- `ODM_ENDIAN_TYPE` maps the build endianness to ODM constants.
- `STA_INFO_T` and `PSTA_INFO_T` map ODM station types to `struct sta_info`.
- `READ_NEXT_PAIR()` advances hardware-image table parsing.
- `COND_ELSE` and `COND_ENDIF` define table conditional markers.

## Control Flow
The header does not run code. `READ_NEXT_PAIR()` is a macro used by generated or table-parsing code to step through value pairs while respecting `ArrayLen`.

## Dependencies
It includes `drv_types.h` for core driver types and `GET_HAL_DATA()`. It depends on `__LITTLE_ENDIAN` for endian selection.

## Integration Points
`odm_precomp.h` includes this first so later ODM headers can use station aliases, endian macros, and `hal_status`. Generated hardware image code and ODM modules rely on these definitions.

## Risks
`GET_ODM()` assumes `HalData` is allocated and contains `odmpriv`; early use before HAL allocation is unsafe. `READ_NEXT_PAIR()` depends on variables named `ArrayLen`, `Array`, and `i` existing in the caller scope, which is convenient but brittle.

## Test/Build Signals
Build catches missing driver types and macro misuse. Runtime validation is indirect: ODM pointer access should be valid after HAL allocation, and generated table parsers should not read past array ends.
