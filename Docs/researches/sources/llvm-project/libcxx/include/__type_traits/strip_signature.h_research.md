# Research: sources/llvm-project/libcxx/include/__type_traits/strip_signature.h

## Purpose
Normalizes function and member-function pointer types into a plain function signature type.

## Important APIs/Data Structures
`__strip_signature<Fp>` specializations and alias `__strip_signature_t<Fp>` strip pointer, class, cv, ref, and `noexcept` decoration from supported callable signatures.

## Control Flow
Partial specializations match free-function pointers and member-function pointers across qualifier combinations and return `R(Args...)`.

## Dependencies
Only includes `__config`.

## Integration Points
Supports callable wrappers and binder internals that need an undecorated signature for storage or overload selection.

## Risks
Coverage must include every cv/ref/noexcept member-function combination. Unsupported callable forms remain incomplete intentionally.

## Test/Build Signals
Static assertions should cover free functions, noexcept functions, member function pointers with cv/ref qualifiers, and alias results.
