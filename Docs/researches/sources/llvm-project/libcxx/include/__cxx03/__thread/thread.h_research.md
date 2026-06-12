# Research: sources/llvm-project/libcxx/include/__cxx03/__thread/thread.h

## Purpose
Declares the C++03 `std::thread` facade, its id hashing/streaming support, and the thread-local cleanup structure used by `notify_all_at_thread_exit` and future shared state readiness. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `_LIBCPP_TEMPLATE_VIS`, `__thread_invoke_pair`, `_Tp`, `__thread_specific_ptr`, `_LIBCPP_EXPORTED_FROM_ABI`, `_LIBCPP_HIDDEN`, `__assoc_sub_state`, `_CharT`, `_Traits`, `_Fp`, `pointer`, `id`, `native_handle_type`, `_InvokePair`, `_PairPtr`, `__thread_local_data`, `__thread_struct`, `notify_all_at_thread_exit`, `__make_ready_at_thread_exit`, `__at_thread_exit`, `get`, `__libcpp_tls_get`, `set_pointer`, `__libcpp_tls_create`.

Representative declarations include: `template <class _Tp>`; `class __thread_specific_ptr;`; `class _LIBCPP_EXPORTED_FROM_ABI __thread_struct;`; `class _LIBCPP_HIDDEN __thread_struct_imp;`; `class __assoc_sub_state;`.

Local/preprocessor macros include: `_LIBCPP___CXX03___THREAD_THREAD_H`.

Compiler/internal builtin hooks referenced: `__make_ready_at_thread_exit`.

## Control Flow
`thread(_Fp)` allocates an invoke-pair containing a new `__thread_struct` and copied functor, calls `__libcpp_thread_create`, releases ownership only on success, and throws `system_error` otherwise. The proxy installs TLS, invokes the functor, and returns `nullptr`; move assignment terminates if replacing a joinable thread.

## Dependencies
`<__cxx03/__condition_variable/condition_variable.h>`, `<__cxx03/__config>`, `<__cxx03/__exception/terminate.h>`, `<__cxx03/__functional/hash.h>`, `<__cxx03/__functional/unary_function.h>`, `<__cxx03/__memory/unique_ptr.h>`, `<__cxx03/__mutex/mutex.h>`, `<__cxx03/__system_error/system_error.h>`, `<__cxx03/__thread/id.h>`, `<__cxx03/__thread/support.h>`, `<__cxx03/__utility/forward.h>`, `<__cxx03/locale>`, `<__cxx03/sstream>`, `<__cxx03/__undef_macros>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_PUSH_MACROS`, `_LIBCPP_POP_MACROS`, `_LIBCPP_HAS_NO_LOCALIZATION`, `_LIBCPP_EXPORTED_FROM_ABI`.

## Integration Points
Forms the bridge between public thread/condition-variable APIs and the platform support layer. The declarations integrate with chrono durations, mutex/condition-variable internals, TLS cleanup, and `system_error` reporting.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix; ABI/visibility macros make signature or layout changes externally observable; diagnostic `static_assert`s can turn subtle substitution changes into hard compile failures; platform error-code handling and TLS cleanup affect resource leaks and termination behavior.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; compile-time assertions document invalid instantiations; exports require matching library definitions at link time; noexcept annotations are part of build verification; best validated by libc++ thread tests covering join/detach, TLS cleanup, sleeps, and platform error paths.
