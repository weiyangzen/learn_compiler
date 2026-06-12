# Research: sources/gcc/libstdc++-v3/src/c++11/compatibility-ldbl-alt128-cxx11.cc

## Purpose
Adds dual-ABI compatibility support for alternate 128-bit `long double` builds by initializing extra locale monetary facets under the C++11 string ABI.

## Important APIs/data structures
- Uses `_GLIBCXX_USE_CXX11_ABI 1` and includes `locale-inst-monetary.h` for `char` and optional `wchar_t`.
- Anonymous aligned buffers hold classic-locale facet storage for `money_get` and `money_put`.
- Helper template `init_facet` invokes a callback with `Facet::id` and the facet instance.
- Exported function `__locale_Impl_init_extra_ldbl128(function<void(const locale::id*, const locale::facet*)>, bool)`.

## Control flow
- Rejects builds without dual ABI or without 128-bit long-double support.
- Instantiates callback type `function<void(const locale::id*, const locale::facet*)>`.
- For `classic == true`, placement-news monetary facets into static buffers with reference count `1`.
- Otherwise allocates normal heap-backed facet instances and passes them to the callback.

## Dependencies
- `<locale>`, `<functional>`, and generated locale instantiation headers.
- Enabled only when `_GLIBCXX_LONG_DOUBLE_ALT128_COMPAT` and dual ABI are configured.

## Integration points
- `src/Makefile.am` adds the file to `ldbl_alt128_compat_cxx11_sources` and compiles it with `LONG_DOUBLE_ALT128_COMPAT_FLAGS -std=gnu++11`.
- `compatibility-ldbl-alt128.cc` calls this helper from the old-ABI locale implementation to install matching C++11-ABI facets.

## Risks
- Placement-new into static buffers assumes facet size and alignment remain stable for the targeted ABI.
- This bridge is highly configuration-specific; building it under the wrong long-double mode is explicitly rejected.

## Test/build signals
- Dedicated compile rules in `src/Makefile.am` are the main build signal.
- Validation should cover locale construction in alternate-128 builds, especially classic locale facet availability under dual ABI.
