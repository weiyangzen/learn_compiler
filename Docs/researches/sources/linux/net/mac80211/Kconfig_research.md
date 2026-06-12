# Research: sources/linux/net/mac80211/Kconfig

## Purpose
`sources/linux/net/mac80211/Kconfig` defines build-time configuration for the generic IEEE 802.11 mac80211 stack, its default rate-control selection, KUnit support, mesh/LED/debugfs/tracing features, and a set of focused debug options.

## Important APIs/data structures
- `MAC80211` is the main tristate and depends on `CFG80211`; it selects crypto, AES/ARC4/CCM/GCM, and CRC32 support.
- `MAC80211_HAS_RC`, `MAC80211_RC_MINSTREL`, `MAC80211_RC_DEFAULT_MINSTREL`, and `MAC80211_RC_DEFAULT` model rate-control availability and default selection.
- `MAC80211_KUNIT_TEST` enables mac80211 KUnit tests when KUnit and mac80211 are enabled.
- Feature toggles include `MAC80211_MESH`, `MAC80211_LEDS`, `MAC80211_DEBUGFS`, and `MAC80211_MESSAGE_TRACING`.
- `MAC80211_DEBUG_MENU` gates debugging choices such as noinline handlers, verbose subsystem logs, debug counters, and station hash sizing.

## Control flow
Kconfig first declares the main stack and a comment for missing CFG80211. When MAC80211 is enabled or modular, it exposes rate-control internals and the default rate-control choice. Independent feature options then depend on MAC80211 and their supporting subsystems. Debug options are grouped under `MAC80211_DEBUG_MENU`; many are intentionally documented as unsuitable for production because they are verbose or remotely triggerable.

## Dependencies
The file depends on broader Kconfig symbols including `CFG80211`, `EXPERT`, `KUNIT`, `KUNIT_ALL_TESTS`, `LEDS_CLASS`, `LEDS_TRIGGERS`, `CFG80211_DEBUGFS`, and `TRACING`. It selects crypto library symbols required by mac80211.

## Integration points
The selected symbols control which mac80211 source files, debug code, trace message support, mesh paths, LED triggers, and KUnit tests are compiled by surrounding Makefiles and preprocessor guards. Driver Kconfig entries can depend on MAC80211 and may rely on a rate-control algorithm being selected.

## Risks
Misconfigured dependencies can expose mac80211 without required cfg80211 or crypto support. Debug options can increase binary size, reduce inlining, add runtime formatting overhead, or expose remotely triggerable log volume. `MAC80211_DEBUG_COUNTERS` notes counters may not be concurrency-safe. `MAC80211_STA_HASH_MAX_SIZE` can force low hash sizes for testing and should normally stay at default.

## Test/build signals
Build signals include `olddefconfig`/`allmodconfig` resolving dependencies, successful builds with MAC80211 built-in and modular, and correct default `MAC80211_RC_DEFAULT="minstrel_ht"` when Minstrel is selected. Runtime/build variants should cover mesh enabled/disabled, LED/debugfs/tracing dependencies, KUnit test builds, debug menu options, and the missing-CFG80211 comment path.
