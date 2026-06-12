# Research: sources/gcc/libgm2/libm2iso/ChanConsts.h

## Purpose
This header gives C and C++ helper code a shared representation of the ISO Modula-2 `ChanConsts.def` open-result enumeration. It is a type bridge that lets native wrappers return semantic file/socket/channel status codes that match the Modula-2 side.

## Important APIs/data structures
- `typedef enum openResults { ... } openResults;`
- Enumerators such as `opened`, `wrongNameFormat`, `wrongFlags`, `tooManyOpen`, `wrongPermissions`, `noSuchFile`, `fileExists`, `wrongFileType`, `noTextOperations`, `alreadyOpen`, and `otherProblem`.

## Control flow
There is no executable control flow in this file. Its effect is entirely through compilation: any consumer that includes the header can return or compare `openResults` values instead of passing raw `errno` values upward.

## Dependencies
- Conceptually derived from the Modula-2 definition file `ChanConsts.def`.
- No compile-time dependencies beyond the C compiler.

## Integration points
- Included by `ErrnoCategory.cc` to map `errno` into `openResults`.
- Included by `wrapsock.c` so socket-open helpers can return the same ISO result vocabulary.
- Acts as part of the ABI contract between native wrappers and generated Modula-2 interfaces in `libm2iso`.

## Risks
- Any mismatch between this C enum ordering and the corresponding Modula-2 definition would cause silent semantic corruption across the language boundary.
- The enum is open-coded rather than generated, so keeping it synchronized depends on manual discipline.

## Test/build signals
- The strongest signal is successful compilation of native wrappers that include the header and successful runtime interpretation of values on the Modula-2 side.
- Changes here should trigger rebuilds of C/C++ sources that depend on `openResults`.
