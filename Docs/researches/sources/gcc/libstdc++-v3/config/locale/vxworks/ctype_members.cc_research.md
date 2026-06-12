# Research: sources/gcc/libstdc++-v3/config/locale/vxworks/ctype_members.cc

## Purpose
Implements VxWorks-specific `ctype_byname<char>` plus the `ctype<wchar_t>` backend, with extra compatibility logic for VxWorks classification width and blank handling.

## Important APIs/Data Structures
- `ctype_byname<char>` swaps in a named locale for non-`C` / non-`POSIX` names.
- `ctype<wchar_t>::_M_convert_to_wmask` maps libstdc++ masks to `wctype` categories.
- Wide virtuals `do_is`, `do_scan_is`, `do_scan_not`, `do_toupper`, `do_tolower`, `do_widen`, `do_narrow`, and `_M_initialize_ctype` are implemented here.

## Control Flow
- Locale replacement mirrors the embedded/newlib pattern.
- Wide-character classification bounds the mask-bit loop at 14 because VxWorks ctype values are stored in a `short int` and larger bit positions would overflow.
- `do_is` and `do_is(range, mask*)` add explicit `isspace` handling so spaces count as `blank`, matching libstdc++ expectations even though VxWorks libc does not classify them that way.
- Widen/narrow and case conversion follow the usual cached-table plus `wctob` fallback pattern.

## Dependencies
- `<locale>`, `<cstdlib>`, `<cstring>`, `<cstdio>`, and VxWorks/newlib-style wide-character APIs (`wctype`, `iswctype`, `towupper`, `towlower`, `wctob`).

## Integration Points
- Provides the wide-character half of libstdc++ locale classification on VxWorks, while the OS-specific narrow `ctype<char>` implementation lives elsewhere.
- The explicit `blank` fix is an integration shim between VxWorks libc semantics and libstdc++ tests.

## Risks
- The 14-bit bound is easy to miss but required to avoid overflow.
- The deliberate `blank` compatibility rule means libstdc++ intentionally diverges from raw VxWorks libc classification.
- Non-ASCII narrowing still depends on `wctob` fidelity.

## Test/Build Signals
- Build coverage should include VxWorks locale support and `_GLIBCXX_USE_WCHAR_T`.
- Useful regressions include `blank` vs `space`, mask-width edge cases, and wide-character classification loops.
