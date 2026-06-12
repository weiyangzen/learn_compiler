# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/string_form.hpp

## Purpose
This header is the top-level associative-container formatter. It chooses how to describe PBDS containers and native wrappers, and it appends mapped-type information to distinguish sets, maps, and nested mapped containers.

## Important APIs/Data Structures
- `detail::pb_ds_string_form<Cntnr>` builds names/descriptions from `ds_string_form` plus mapped-type classification.
- `mapped_string_form` specializes naming for `size_t`, `basic_type`, `int`, `char`, and `__gnu_pbds::null_type`.
- `detail::native_string_form<Cntnr>` delegates to native adapters' `name()` and `desc()`.
- Public `string_form<Cntnr>` selects PBDS or native formatting based on `Cntnr::container_category`.

## Control Flow
- Compile-time tag dispatch routes native hash/tree wrappers to `native_string_form`; all other tags use PBDS formatting.
- `name()` and `desc()` are built compositionally, with mapped-type information added after the container-family description.

## Dependencies
- Includes PBDS type utilities and tags, native wrapper headers, `template_policy.hpp`, detailed PBDS string form helpers, `regression/basic_type.hpp`, and `<io/xml.hpp>`.

## Integration Points
- Widely used by PBDS performance XML formatters to label associative container results.
- Bridges between pure PBDS containers and native baselines under one reporting API.

## Risks
- Mapped-type deduction is based on ad hoc overloads; an unsupported mapped type falls back to recursive container formatting only if it matches the expected shape.
- Naming stability matters because benchmark consumers may compare result sets across runs.

## Test/Build Signals
- No direct test body.
- Formatting errors show up in benchmark labels or as template instantiation failures in dependent tests.
