# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/ext.manip/get_money.pass.cpp

## Purpose
This iostream formatting test validates the extended manipulator `std::get_money` under an English UTF-8 locale. It uses custom stream buffers and locale-sensitive assertions to check parsing or formatting behavior.

Standard synopsis cues from the file: `<iomanip>` `template <class moneyT> T7 get_money(moneyT& mon, bool intl = false);` `Bionic has minimal locale support, investigate this later.` `XFAIL: LIBCXX-ANDROID-FIXME` `REQUIRES: locale.en_US.UTF-8`.

## Important APIs/data structures
Important APIs/data structures include local test routines `testbuf`, `main`; helper data structures `testbuf`; type aliases or typedefs including `std::basic_string<CharT> string_type`, `std::basic_streambuf<CharT> base`; custom `basic_streambuf` test buffers and standard stream state APIs.

## Control flow
The test creates a locale-equipped stream, attaches a purpose-built stream buffer, applies the manipulator, and verifies the parsed `money`/`tm` value or emitted characters and stream state.

## Dependencies
direct includes `<cassert>`, `<iomanip>`, `<istream>`, `<streambuf>`, `"test_macros.h"`, `"platform_support.h"`; libc++ test macros for dialect, exception, wide-character, and noexcept checks; installed `locale.en_US.UTF-8` support.

## Integration points
It integrates with the libc++ iostream conformance suite and exercises the interaction among stream buffers, locales, sentry/state management, and formatted input/output facets.

## Risks
locale availability, wide-character support, and implementation-defined numeric conversion edges can make failures platform-sensitive; stream state bits and exception masks must be asserted precisely because a correct value with wrong `failbit`/`eofbit` behavior is still nonconforming.

## Test/build signals
lit directives: XFAIL: LIBCXX-ANDROID-FIXME; REQUIRES: locale.en_US.UTF-8; 4 assertion-style checks in 100 source lines; passing run requires correct formatted I/O state transitions and any declared locale feature.
