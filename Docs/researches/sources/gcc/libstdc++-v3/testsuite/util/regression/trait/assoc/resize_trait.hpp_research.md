# Research: sources/gcc/libstdc++-v3/testsuite/util/regression/trait/assoc/resize_trait.hpp

## Purpose
Declares a capability trait indicating whether an associative container exposes external resize access.

## Important APIs/Data Structures
- Primary template `regression_test_resize_traits<Cntnr, Tag>` sets `value = false`.
- `regression_test_hash_resize_traits<Cntnr>` reads `Cntnr::resize_policy::external_size_access`.
- `cc_hash_tag` and `gp_hash_tag` specializations inherit the hash-specific trait.

## Control Flow
- Compile-time dispatch only.
- The container category determines whether resize capability is assumed false or read from hash policy metadata.

## Dependencies
- `ext/pb_ds/assoc_container.hpp`.

## Integration Points
- Used by `assoc/trait.hpp` to expose `resize` support to the regression harness.
- Lets random-regression code avoid calling resize-related APIs on unsupported container categories.

## Risks
- Assumes specific PBDS resize-policy structure for hash containers.
- Non-hash containers with resize-like APIs are ignored unless explicitly specialized.

## Test/Build Signals
- No runtime behavior.
- Template-instantiation failures would show up in downstream regression code if the nested policy contract changes.
