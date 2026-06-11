# Research: sources/llvm-project/clang/lib/CodeGen/CGObjCRuntime.h

Source group: `group-004883-6976c1480344`
Grouped report: `Docs/researches/groups/group-004883-6976c1480344_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGObjCRuntime.h`
- **Purpose:** Abstract interface for Objective-C runtime-specific code generation, plus shared protected helpers and common policy queries.
- **Important symbols/configuration:** The class exposes a large virtual surface: metadata emission (`GenerateClass`, `GenerateCategory`, `GenerateProtocol`), message sends (`GenerateMessageSend`, `GenerateMessageSendSuper`, specialization hook), selectors, EH types, constant literals, property helpers, ARC/GC hooks, ivar access, block/byref layout, and statement lowering for `@try`, `@throw`, and `@synchronized`. `MessageSendInfo` packages the chosen `CGFunctionInfo` and messenger pointer type. Factory functions `CreateGNUObjCRuntime` and `CreateMacObjCRuntime` choose concrete backends.
- **Dependencies:** Couples Clang AST ObjC declarations/expressions, CodeGen abstractions (`CGBuilder`, `CGCall`, `CGCleanup`, `CGValue`), LLVM IR value/type classes, and ABI-specific concepts like selectors and block layouts.
- **Integration role:** This is the central contract between generic Clang code generation and concrete Objective-C ABI/runtime implementations. Shared helpers in the protected section let subclasses reuse common behavior while overriding ABI-specific pieces.
- **Risks:** The interface is broad and stateful, so subclasses must keep many behaviors consistent across ARC, EH, direct methods, property access, and metadata layout. Comments note some methods should be pure virtual but are not, which implies legacy/partial subclass constraints. Multiple TODO/FIXME notes indicate design debt around ivar layout, direct-method checks, and class-realization analysis.
- **Study notes:** The header separates policy questions from emission hooks: for example, `canMessageReceiverBeNull` and `canClassObjectBeUnrealized` inform runtime optimizations without directly emitting calls. Constant literal emission is explicitly part of the runtime contract, which explains the nearby Mac-specific utility header.
