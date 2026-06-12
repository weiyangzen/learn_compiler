# Research: sources/gcc/libstdc++-v3/include/bits/enable_special_members.h

## Purpose
This header provides mixin templates that let libstdc++ conditionally default or delete special member functions. It exists so internal types can express copy/move/default-construction/destruction enablement through inheritance instead of hand-writing many repetitive special-member combinations.

## Important APIs/Data Structures
- `_Enable_default_constructor_tag` is a small tag used to bypass deleted default constructors when other constructors still need to initialize the mixin base.
- `_Enable_default_constructor<_Switch, _Tag>` defaults all special members when `_Switch` is true and deletes the default constructor when false.
- `_Enable_destructor<_Switch, _Tag>` has a deleted destructor specialization for `_Switch == false`.
- `_Enable_copy_move<_Copy, _CopyAssignment, _Move, _MoveAssignment, _Tag>` is specialized across all combinations to default or delete copy/move constructors and assignments.
- `_Enable_special_members<_Default, _Destructor, _Copy, _CopyAssignment, _Move, _MoveAssignment, _Tag>` composes the three helper mixins into one base class.
- `_Tag` exists purely to make otherwise identical mixin bases unique and avoid ambiguity in multiple inheritance.

## Control Flow
1. Internal library code selects a boolean pattern describing which special members should exist.
2. `_Enable_special_members` privately inherits the corresponding default-constructor, destructor, and copy/move mixins.
3. Template specialization resolves at compile time to one of the explicit `= default` / `= delete` combinations.
4. The resulting derived type gains or loses the relevant special members through normal C++ base-class special-member rules, without runtime behavior.

## Dependencies
- Includes only `bits/c++config.h` and otherwise relies on core language special-member semantics.
- Does not depend on `<type_traits>` or concepts; the logic is encoded entirely via template specialization.

## Integration Points
- Used as an internal base by libstdc++ classes that need SFINAE-friendly or conditionally trivial special-member behavior.
- Lets higher-level wrappers centralize enable/disable policy while preserving clean public APIs.
- The `_Enable_default_constructor_tag` constructor is specifically designed to support derived constructors even when ordinary default construction is deleted.

## Risks
- This file encodes a full matrix of copy/move assignment and constructor combinations; a wrong specialization would silently alter generated operations across multiple library types.
- Deleted destructors and constructors can have surprising effects on derived-class implicit generation, so consumers need to understand the language rules precisely.
- Because behavior is inherited, debugging missing special members can be non-obvious when this mixin is used indirectly.

## Test/Build Signals
- Compile-time tests are the primary signal: `is_*constructible`, `is_*assignable`, and triviality/property checks on wrapper types that inherit these mixins.
- Any library types that conditionally expose copy or move operations based on template arguments indirectly validate this header during build and conformance testing.
