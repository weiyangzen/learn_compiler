# Research: sources/gcc/libstdc++-v3/config/locale/ieee_1003.1-2001/c_locale.cc

## Purpose
Implements the fallback locale hooks for the IEEE 1003.1-2001 backend, intentionally reducing most locale behavior to classic-C defaults.

## Important APIs/Data Structures
- `locale::facet::_S_create_c_locale`, `_S_destroy_c_locale`, and `_S_clone_c_locale` are stubbed out.
- `numpunct<char>` / `numpunct<wchar_t>` initializers install classic numeric punctuation.
- `moneypunct<char>` / `moneypunct<wchar_t>` initializers install classic monetary punctuation and default patterns.

## Control Flow
- Locale create/destroy are effectively no-ops, and clone returns a default-constructed `__c_locale`.
- Numeric and monetary initialization paths do not branch on named locales; they always populate classic-C data.

## Dependencies
- `<locale>` and the `__c_locale` declaration from the matching header.

## Integration Points
- Provides the symbols expected by the generic locale-facet machinery when libstdc++ is built without the richer GNU locale backend.
- Message catalogs are handled separately in `messages_members.*`.

## Risks
- Named locales silently behaving like `C` can hide feature gaps.
- If this backend ever needs to carry real locale state, these stubs would become a major expansion point.

## Test/Build Signals
- Build coverage should confirm these fallback symbols are present. Runtime tests should expect stable C-locale formatting rather than locale diversity.
