# Research: sources/linux/net/wireless/Kconfig

## Purpose
Defines build-time configuration for Linux wireless configuration support, including cfg80211, legacy wireless extensions, regulatory database policy, debugfs, CRDA support, and KUnit tests.

## Important APIs/Data Structures
This is Kconfig metadata rather than C API. Key symbols are `CFG80211`, `WIRELESS_EXT`, `WEXT_CORE`, `WEXT_PROC`, `WEXT_PRIV`, `NL80211_TESTMODE`, `CFG80211_DEVELOPER_WARNINGS`, `CFG80211_CERTIFICATION_ONUS`, regulatory database options, `CFG80211_DEFAULT_PS`, `CFG80211_DEBUGFS`, `CFG80211_CRDA_SUPPORT`, `CFG80211_WEXT`, and `CFG80211_KUNIT_TEST`.

## Control Flow
The file first declares legacy WEXT symbols, then exposes `CFG80211` as a tristate. When `CFG80211` is enabled, nested options control optional nl80211 test mode, developer warnings, certification-sensitive regulatory relaxations, signed regdb handling, default powersave, debugfs entries, CRDA compatibility, WEXT compatibility, and cfg80211 KUnit tests.

## Dependencies
`CFG80211` selects `FW_LOADER` and `CRC32`, and selects `CRYPTO_SHA256` when kernel regdb keys are used. Signed regulatory database support selects `SYSTEM_DATA_VERIFICATION`. Debugfs depends on `DEBUG_FS`; KUnit tests depend on `KUNIT` and `CFG80211`; several regulatory relaxations depend on `CFG80211_CERTIFICATION_ONUS`.

## Integration Points
The symbols feed `net/wireless/Makefile` object selection and conditional compilation across cfg80211 sources, including debugfs, WEXT compatibility, shipped certificates, extra certificates, and test directories.

## Risks
Regulatory options explicitly shift compliance responsibility to system integrators. Enabling testmode can expose factory/debug commands not meant for ordinary user systems. `CFG80211_DEFAULT_PS` changes default runtime behavior for station devices. Hidden/default symbols such as WEXT support can unexpectedly compile legacy compatibility code.

## Test/Build Signals
Build matrix should include `CFG80211=y`, `CFG80211=m`, debugfs on/off, WEXT on/off, signed regdb on/off, and `CFG80211_KUNIT_TEST`. Kconfig dependency checks should ensure certificate and CRDA paths select or omit generated objects as intended.
