# Research: sources/gcc/libobjc/objc-private/selector.h

## Purpose
`objc-private/selector.h` declares the runtime-private selector representation and registration helpers. It is the internal layer beneath the public selector type `SEL`.

## Important APIs/Data Structures
The header defines `struct objc_selector { void *sel_id; const char *sel_types; }` and the inline comparison helper `sel_eq`. It declares `__objc_selector_max_index`, `__objc_init_selector_tables`, `__objc_register_selectors_from_class`, `__objc_register_selectors_from_list`, `__objc_register_selectors_from_description_list`, `__objc_register_selectors_from_module`, `sel_is_mapped`, and `sel_get_any_uid`.

## Control Flow
The only direct runtime logic here is `sel_eq`, which treats null selectors specially and otherwise compares the canonical `sel_id`. The rest of the header describes the selector-table lifecycle: initialize tables, register selectors from classes/modules/protocol descriptions, and query whether a selector has already been mapped.

## Dependencies
The header depends on Objective-C base types like `SEL` and `Class`, plus method and method-description structures defined before inclusion. It intentionally avoids exposing the selector-table storage strategy itself.

## Integration Points
`init.c` uses the registration entry points while loading modules and protocols, and `__objc_send_load_using_method_list` uses `sel_eq` to identify the `load` selector efficiently. Public messaging and reflection APIs built on `SEL` rely on these private mapping hooks to convert compiler-emitted strings into canonical runtime selectors.

## Risks
Selector identity depends on correct canonicalization of `sel_id`; if registration and comparison drift apart, method lookup and protocol matching break subtly. The mapped-versus-unmapped distinction is also private, so callers outside the runtime should not cache assumptions about partially registered selectors.

## Test/Build Signals
Build success requires every selector-registration call site to see consistent structure and function declarations. Runtime signals are canonical selector equality, successful module selector patch-up during `__objc_exec_class`, and stable lookup behavior for selectors shared across classes and protocols.
