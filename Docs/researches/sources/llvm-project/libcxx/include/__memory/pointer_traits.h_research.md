# Research: sources/llvm-project/libcxx/include/__memory/pointer_traits.h

## Purpose
Implements `std::pointer_traits`, the standard customization layer for raw and fancy pointer types.

## Important APIs/Data Structures
Defines element-type detection, pointer rebinding helpers, difference-type detection, `pointer_traits<_Ptr>`, raw-pointer specialization, `to_address`, and internal pointer-of/resettable-smart-pointer helpers used by out-pointer adapters.

## Control Flow
Compile-time detection selects nested `element_type`, `difference_type`, and `rebind` when available, otherwise falls back to template-parameter extraction. `pointer_to` delegates to pointer-provided APIs or raw address operations. `to_address` unwraps raw pointers directly or recursively follows `operator->`.

## Dependencies
Uses `addressof`, detection idioms, conditional/decay traits, SFINAE helpers, and forwarding.

## Integration Points
Allocator traits, fancy-pointer containers, `out_ptr`, and `inout_ptr` all rely on this header.

## Risks
Fancy pointer support is template-sensitive. Missing or malformed `rebind` members produce hard diagnostics by design. `to_address` recursion must avoid accepting function pointers incorrectly.

## Test/Build Signals
Cover raw pointers, custom fancy pointers, rebind fallbacks, missing element types, `pointer_to`, `to_address`, and smart-pointer helper concepts.
