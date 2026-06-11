# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepArch.h

Source group: `group-006503-71c03ed920b3`
Grouped report: `Docs/researches/groups/group-006503-71c03ed920b3_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepArch.h`
Purpose: small architecture-version mapping header for Hexagon CPUs.

Important symbols/configuration:
- `Hexagon::ArchEnum`: enumerates supported architectural generations from `V5` through `V81`, plus `NoArch` and `Generic`.
- `getCpu(StringRef CPU) -> std::optional<ArchEnum>`: canonical string-to-arch mapper using `StringSwitch`.

Dependencies/integration:
- Depends only on `StringSwitch`, `StringRef`, and `std::optional`.
- Likely consumed by subtarget parsing and feature selection code elsewhere in the Hexagon backend.

Integration role:
- Centralizes CPU-name normalization, including aliases like `generic -> V5`, `hexagonv67t -> V67`, `hexagonv71t -> V71`.
- Returning `std::nullopt` on unknown strings forces callers to handle unsupported CPUs explicitly.

Risks:
- `ArchEnum::Generic` exists but `getCpu("generic")` returns `V5`, not `Generic`; that is probably intentional but worth remembering.
- CPU alias coverage is explicit and closed; newly added architecture strings must be kept in sync manually.

Study notes:
- This file is a thin policy boundary between frontend CPU strings and backend architectural enums.
- The meaningful detail is the alias table, not the enum itself.
