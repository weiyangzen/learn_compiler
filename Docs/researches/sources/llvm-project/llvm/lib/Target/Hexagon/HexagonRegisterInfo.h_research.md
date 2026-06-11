# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRegisterInfo.h

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRegisterInfo.h`
Purpose: public interface for Hexagon register-info behavior exposed to the rest of codegen. Important API points are frame-index elimination, scavenging requirements, coalescing policy, frame/stack register queries, Hexagon-specific subregister translation, caller-saved queries by register class, and helpers for global/fake/EH-return save registers.

Dependencies/integration: extends generated `HexagonGenRegisterInfo`; the nested `Hexagon::ps_sub_lo/ps_sub_hi` enum provides target-generic pseudo subreg indices that `getHexagonSubRegIndex` maps onto concrete TableGen indices. Study note: this header is the contract tying register semantics in `.td` files to runtime codegen decisions in `HexagonRegisterInfo.cpp`.
