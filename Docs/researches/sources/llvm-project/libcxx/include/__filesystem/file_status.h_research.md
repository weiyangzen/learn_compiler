# Research: sources/llvm-project/libcxx/include/__filesystem/file_status.h

## Purpose
This header defines `std::filesystem::file_status`, the value type pairing a filesystem object kind with permissions.

## Important APIs/Data Structures
`file_status` stores `file_type __ft_` and `perms __prms_`. It provides default and explicit construction, copy/move operations, observers `type()` and `permissions()`, modifiers of the same names, and C++20 equality.

## Control Flow
The default constructor delegates to `file_type::none`; explicit construction defaults permissions to `perms::unknown`. All operations are simple value access or mutation.

## Dependencies
It depends on `<__config>`, `file_type`, and `perms`.

## Integration Points
`operations.h`, `directory_entry`, and filesystem predicates use `file_status` as the common status transport between OS queries and public predicates.

## Risks
`file_type::none`, `not_found`, and `unknown` have different meanings; predicates depend on preserving those distinctions.

## Test/Build Signals
Tests should cover default state, explicit type/permission state, predicate interactions through `operations.h`, and C++20 equality availability.
