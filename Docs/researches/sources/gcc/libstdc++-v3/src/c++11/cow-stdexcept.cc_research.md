# Research: sources/gcc/libstdc++-v3/src/c++11/cow-stdexcept.cc

## Purpose
Implements standard exception classes so their internal message storage remains copy-on-write `std::string` even in dual-ABI builds, and adds transactional-memory support clones for those exception operations.

## Important APIs/data structures
- Defines copy/move constructors and assignments for `logic_error` and `runtime_error`, plus `const char*` constructors for the standard derived exception classes.
- In dual-ABI builds, defines bridge type `__cow_string` and conversion constructor `__sso_string::__sso_string(const string&)`.
- Transactional Memory helpers include `_txnal_cow_string_*`, `_txnal_logic_error_get_msg`, `_txnal_runtime_error_get_msg`, and macro-generated constructors/destructors for transactional clones.
- Uses weak libitm references such as `_ITM_RU1`, `_ITM_memcpy*`, `_ITM_addUserCommitAction`, and transactional `new[]`/`delete`.

## Control flow
- Compiles `<stdexcept>` with `_GLIBCXX_USE_CXX11_ABI 0` and redefines copy operations around COW strings.
- Supplies out-of-line constructors so exception classes continue storing messages in the old representation.
- In dual-ABI mode, builds a bridge `__cow_string` wrapper over `std::string` layout and exports its members.
- Transactional support manually constructs exception objects, transactionally copies message bytes, transactionally reads the message pointer for `what()`, and defers string disposal to a commit action.
- Macro `CTORDTOR` mass-produces transactional constructors, destructors, and `what()` overrides for all standard logic/runtime exception classes.

## Dependencies
- `<stdexcept>` plus internal transactional-memory hooks enabled by `_GLIBCXX_TM_TS_INTERNAL`.
- Optional libitm support via weak references and C99 integer types.
- Dual-ABI configuration for the `__cow_string` bridge paths.

## Integration points
- Listed in `src/c++11/Makefile.am` runtime sources and central to preserving legacy exception ABI in dual-ABI builds.
- Interacts with libitm when available but avoids a hard dependency through weak symbols.

## Risks
- This file mixes exception ABI preservation, string ABI bridging, and transactional-memory cloning, which makes it unusually sensitive to object layout changes.
- The TM support deliberately reaches into string internals and depends on undocumented invariants about COW string reference management.
- Weak-link behavior means TM paths can vary by toolchain/runtime availability.

## Test/build signals
- Built unconditionally in hosted C++11 runtime sources, with additional behavior gated by dual ABI and TM macros.
- Validation should include exception copy/move behavior, `what()` stability, old/new ABI interoperability, and TM-enabled builds where libitm is present.
