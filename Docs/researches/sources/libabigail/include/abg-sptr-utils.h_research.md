# Research: sources/libabigail/include/abg-sptr-utils.h

Source group: `group-004733-3ab3865ca954`
Grouped report: `Docs/researches/groups/group-004733-3ab3865ca954_research.md`

## `sources/libabigail/include/abg-sptr-utils.h`
Purpose: provides small utilities for wrapping C-style resources in `std::shared_ptr`.

Important symbols/configuration:
- `sptr_utils::build_sptr(T* p)` and `build_sptr()` are declared as templates intended to be specialized per wrapped C type.
- `noop_deleter` is a generic deleter that intentionally does nothing.

Dependencies:
- Includes `<regex.h>` and `<memory>`. The regex include suggests some specializations probably target POSIX regex objects elsewhere.
- Uses only `std::shared_ptr` in the interface.

Integration role:
- This header standardizes ownership adaptation for C APIs used inside libabigail.
- `noop_deleter` supports non-owning shared pointers where lifetime is managed externally.

Risks:
- Templates are only declared here, not defined generically; missing specializations will fail at link or compile time depending on usage.
- `noop_deleter` can hide lifetime bugs by making shared ownership look real when it is not.

Study notes:
- Look for explicit `build_sptr` specializations in source files to see which C resources are wrapped and with what deleters.
- Treat `noop_deleter` uses as suspicious until the external lifetime is clear.
