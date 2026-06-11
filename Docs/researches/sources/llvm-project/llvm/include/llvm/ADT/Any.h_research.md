# Research: sources/llvm-project/llvm/include/llvm/ADT/Any.h

Source group: `group-006150-cd513295ff4b`
Grouped report: `Docs/researches/groups/group-006150-cd513295ff4b_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/Any.h`
Purpose: LLVM’s `std::any`-like type-erased container for copyable values, with cross-DSO type identity handling.

Important symbols/configuration:
- `Any` stores `std::unique_ptr<StorageBase>`.
- `StorageImpl<T>` owns a `T`, supports cloning, and reports a type ID via address of `TypeId<T>::Id`.
- `TypeId<T>::Id` is explicitly non-const and initialized to `1` to avoid linker/section issues across compilers and DSOs.
- `any_cast` overloads assert on bad casts for reference/value forms and return null for pointer forms.

Dependencies:
- Uses LLVM `remove_cvref_t` helper and `Compiler.h`; otherwise standard `<memory>` and type traits.

Integration role:
- Provides lightweight type erasure in LLVM codebases that cannot rely uniformly on `std::any` behavior or want LLVM-specific ABI/linkage handling.

Risks:
- Only copy-constructible payloads are accepted by the forwarding constructor.
- Wrong non-pointer `any_cast` is assertion-based, not exception-based.
- Type identity depends on the exact decayed type; cv/ref mismatches are normalized, but distinct aliases/types still differ.

Study notes:
- The DSO/linker comments are core to understanding why this exists instead of a trivial `std::any` wrapper.
- The SFINAE on the forwarding constructor is there to avoid recursive copy-constructibility problems with types convertible from `Any`.
