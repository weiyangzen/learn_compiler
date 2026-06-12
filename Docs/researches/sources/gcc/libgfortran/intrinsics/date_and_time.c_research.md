# Research: sources/gcc/libgfortran/intrinsics/date_and_time.c

## Purpose
This file implements the standard `DATE_AND_TIME` intrinsic and several nonstandard time/date helpers: `SECNDS`, `ITIME`, `IDATE`, `GMTIME`, and `LTIME`.

## Important APIs/Data Structures
The main export is `date_and_time`, which can populate three Fortran strings and a rank-1 integer descriptor. Supporting exports include `secnds`, `itime_i4`, `itime_i8`, `idate_i4`, `idate_i8`, `gmtime_i4`, `gmtime_i8`, `ltime_i4`, and `ltime_i8`. The file also defines a compatibility `gmtime_r` wrapper when the re-entrant API is missing.

## Control Flow
`date_and_time` calls `gf_gettime`, derives local and UTC `struct tm` values, computes the zone offset in minutes with a year-boundary correction for `tm_yday`, and then fills requested string and array outputs. When time retrieval fails, it blank-fills strings and writes huge negative sentinel values. The nonstandard helpers mostly gather time data into temporary C arrays and then scatter them through Fortran descriptors with stride-aware loops; `secnds` is implemented on top of `date_and_time`.

## Dependencies
It depends on `libgfortran.h`, `<string.h>`, `<assert.h>`, `time_1.h`, `gf_gettime`, `localtime_r`, `gmtime_r`, `time`, `fmod`, descriptor macros, and optional 16-byte integer support.

## Integration Points
This file is the central calendar/time formatting module for libgfortran intrinsics. Several compatibility intrinsics are intentionally layered on top of the standard machinery so timestamp semantics stay aligned.

## Risks
Timezone and calendar computations are notoriously platform-sensitive; the explicit `tm_yday` correction exists because edge cases near year boundaries already caused bugs. The VALUES array also supports multiple integer element sizes, so conversion logic must preserve sentinel behavior across kinds. Several helper routines assert minimum descriptor extents instead of producing a Fortran runtime error.

## Test/Build Signals
Tests should cover all optional arguments to `DATE_AND_TIME`, timezone offsets around UTC day boundaries, failure paths from `gf_gettime`, VALUES arrays with 2/4/8/16-byte integer elements, and nonstandard helper routines with nonunit strides.
