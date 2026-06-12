# Research: sources/gcc/libstdc++-v3/include/experimental/bits/net.h

## Purpose

This header provides low-level support machinery for the experimental Networking TS implementation. It does not define sockets or resolvers themselves; instead, it establishes common traits, adapter base classes, error-handling helpers, and concept-style requirement checks that higher networking types build on.

## Important APIs and Data Structures

- `template<class _CompletionToken, class _Signature, class> class async_result;`
  - Forward declaration for asynchronous completion-token customization.
- `using __deduced_t`
  - Alias that extracts `async_result<decay_t<_CompletionToken>, _Signature, void>::return_type`, matching the TS's "DEDUCED" return-type pattern.
- `struct __throw_on_error`
  - RAII helper carrying an `error_code`.
  - Converts to `error_code&` for APIs that want an output parameter.
  - Throws `system_error` in its destructor if the code was set.
- `template<typename _Tp, bool = true> struct __sockopt_base`
  - Generic storage and wire-format adapter for socket options.
  - Exposes `data`, `size`, and `resize` methods expected by gettable/settable socket option requirements.
- Specializations of `__sockopt_base<bool>` and `__sockopt_base<int>`
  - Normalize boolean options to integer storage while still exposing boolean or integer accessors.
- `template<typename _Derived, typename _Tp = int> struct __sockopt_crtp`
  - CRTP layer that supplies assignment plus `level()` and `name()` accessors via `_Derived::_S_level` and `_Derived::_S_name`.
- `namespace __detail`
  - Provides either C++20 concepts or pre-C++20 trait checks for protocol and endpoint requirements:
    - `__protocol_like`
    - `__endpoint_base`, `__endpoint`
    - `__protocol_base`, `__protocol`
    - `__acceptable_protocol`
    - `__inet_protocol`
  - In pre-concepts mode, mirrored by `__is_endpoint`, `__is_protocol`, `__is_acceptable_protocol`, `__is_inet_protocol`, and variable templates.

## Control Flow

- Error handling is intentionally two-mode:
  - APIs can accept a normal `error_code&`.
  - Or they can bind a `__throw_on_error` temporary, fill its `error_code`, and let destruction translate failure into an exception.
- Socket option control flow is structural rather than algorithmic:
  - `data()` exposes storage for syscalls.
  - `size()` reports the buffer width.
  - `resize()` rejects unexpected sizes with `__throw_length_error`, ensuring option wrappers cannot silently reinterpret wrong-sized kernel results.
- Requirement checking splits by language level:
  - In builds with concepts, `concept` definitions enforce endpoint/protocol contracts declaratively.
  - In older builds, `enable_if_t`, `decltype`, and trait composition emulate the same constraints.
- `__sockopt_crtp` relies on static members in derived types, so option classes inherit a uniform interface while supplying only protocol constants and storage type.

## Dependencies

- Direct includes: `<type_traits>`, `<system_error>`, `<experimental/netfwd>`, and `<concepts>` for C++20-and-later builds.
- Depends on other networking TS declarations from `experimental/netfwd`, including `basic_socket` and `ip::basic_resolver`.
- Uses libstdc++ internal traits and helpers such as `__and_`, `__void_t`, and `_GLIBCXX_THROW_OR_ABORT`.
- Assumes availability of `system_error`, `error_code`, `system_error`, and `__throw_length_error`.

## Integration Points

- Higher networking types use `async_result` and `__deduced_t` to define asynchronous initiating function return types.
- Concrete socket-option wrappers can inherit from `__sockopt_crtp` to satisfy TS socket-option concepts with minimal boilerplate.
- Protocol and endpoint types across the Networking TS are validated against the concepts/traits in `__detail`.
- The file bridges two library eras:
  - modern concept-based constraints for newer compilers,
  - fallback SFINAE traits for older supported language modes.

## Risks

- `__throw_on_error` throws from its destructor when an error is present. That is deliberate, but it is still dangerous if an instance is destroyed during stack unwinding from another exception.
- The concepts/traits encode semantic requirements only through signatures and type relationships; they cannot prove behavioral correctness of endpoints or protocols.
- `__sockopt_base<bool>` stores data as `int`, which matches common socket APIs but assumes platform conventions about boolean socket-option representation.
- There are two parallel requirement systems, concept-based and SFINAE-based. Any drift between them would create language-version-specific acceptance bugs.

## Test/Build Signals

- The header is enabled only for `__cplusplus >= 201402L`, with additional concept support when `__cplusplus > 201703L` and `__cpp_lib_concepts` is available.
- Compile-time validation is the primary signal:
  - protocol and endpoint types should either satisfy the concepts/traits or fail cleanly.
  - derived socket-option wrappers must expose `_S_level` and `_S_name`.
- The existence of both concept and non-concept implementations implies the networking layer should be built and exercised in multiple language modes to catch divergence.
- There are no direct runtime algorithms here beyond error translation and size checking, so runtime coverage would likely come indirectly through higher-level socket and resolver tests.
