# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachinePassRegistry.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachinePassRegistry.h`
- Purpose: implements legacy-style registry/listener infrastructure for machine pass constructors and command-line parsing.
- Important symbols: `MachinePassRegistryListener` observes add/remove events; `MachinePassRegistryNode` stores name/description/constructor; `MachinePassRegistry` maintains the linked list, default constructor, and listener; `RegisterPassParser` wires a registry into `cl::parser` options and updates dynamically as nodes appear/disappear.
- Dependencies: `StringRef`, `Passes.h`, `CommandLine`.
- Integration role: supports pass selection/registration mechanisms in older codegen infrastructure and CLI-driven pass choice.
- Risks: the registry intentionally has no constructor to avoid static-init-order problems, so correct zero-initialization assumptions matter; `setDefault(StringRef)` asserts if the name was never registered.
- Study notes: this is legacy infrastructure compared to `MachinePassManager.h`; useful when tracing older target pass registries and `cl::opt` plumbing.
