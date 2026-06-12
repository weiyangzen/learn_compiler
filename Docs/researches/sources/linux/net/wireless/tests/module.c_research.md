# Research: sources/linux/net/wireless/tests/module.c

## Purpose
`module.c` supplies module metadata for the cfg80211 KUnit test module.

## Important APIs/Data Structures
- `MODULE_LICENSE("GPL")` declares GPL licensing for the aggregate test module.
- `MODULE_DESCRIPTION("tests for cfg80211")` describes the module.

## Control Flow
- There is no executable test logic in this file. Module metadata is consumed by kernel module infrastructure.

## Dependencies
- Includes `linux/module.h`.
- Built with the other cfg80211 KUnit test objects by the tests Makefile.

## Integration Points
- Provides metadata for `cfg80211-tests.o`, while individual test suites are registered in `chan.c`, `fragmentation.c`, and `scan.c`.

## Risks
- Minimal risk. Missing or incorrect license metadata can affect module loading or symbol access expectations.

## Test/Build Signals
- Successful cfg80211 KUnit module build includes this object.
- Module introspection should show the GPL license and cfg80211 test description.
