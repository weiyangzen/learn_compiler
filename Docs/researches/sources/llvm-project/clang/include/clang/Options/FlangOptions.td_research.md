# Research: sources/llvm-project/clang/include/clang/Options/FlangOptions.td

Source group: `group-004806-fd444d6a3f3f`
Grouped report: `Docs/researches/groups/group-004806-fd444d6a3f3f_research.md`

## `sources/llvm-project/clang/include/clang/Options/FlangOptions.td`

- **Purpose:** TableGen source defining Flang and `fc1` command-line options, including GNU Fortran compatibility flags, Flang-only driver flags, frontend-only debug/actions, and option visibility/grouping metadata used to generate the shared Clang/Flang option table.
- **Important symbols/configuration:**
  - `flang_ignored_w_Group` and `multiclass FlangIgnoredDiagOpt<string name>` define a reusable pattern for unsupported `-W...` flags that should be claimed and diagnosed instead of treated as unknown.
  - Large gfortran compatibility surface: `A_DASH`, `static_libgfortran`, many `Joined`/`Flag` options, and multiple `BooleanFFlag`/`OptInFC1FFlag`/`BoolOptionWithoutMarshalling` expansions.
  - Visibility partitions are central:
    - `Visibility<[FlangOption]>` for driver-visible Flang options.
    - `let Visibility = [FC1Option, FlangOption]` for options shared between driver and frontend.
    - `let Visibility = [FC1Option]` for frontend-only actions/debug switches.
  - ABI/codegen-relevant toggles include `fdefault_*`, `fdisable_*`, `flarge_sizes`, `fno_automatic`, `frepack-arrays`, `stack-arrays`, `safe-trampoline`, `unsafe-cray-pointers`, `fhermetic-module-files`, `ffast-real-mod`, `frealloc_lhs`, `fcoarray`, and `fdo-concurrent-to-openmp=`.
  - Module/preprocessing controls include `module_dir`, alias `-J`, `module_suffix`, `fintrinsic-modules-path`, `cpp`/`nocpp`, `fpreprocess-include-lines`, `fno_reformat`.
  - Frontend debug/action options expose parser/semantic/FIR inspection paths: `fdebug_*`, `emit_fir`, `emit_hlfir`, `test_io`, `fget_definition`.
- **Dependencies:** Relies on TableGen classes/macros defined elsewhere such as `OptionGroup`, `Flag`, `Joined`, `Separate`, `Alias`, `BooleanFFlag`, `OptInFC1FFlag`, `OptOutFC1FFlag`, `BoolOptionWithoutMarshalling`, and shared option groups like `f_Group`, `gfortran_Group`, `Link_Group`, `Action_Group`, `Preprocessor_Group`, `CompileOnly_Group`, `W_Group`.
- **Integration role:** This is a schema/input file for generated option IDs/help/visibility metadata consumed by the Clang/Flang driver stack; the option names here must match downstream parsing, diagnostics, and codegen behavior.
- **Risks:**
  - Unsupported `-W...` flags are intentionally accepted with warning behavior; this preserves compatibility but can hide user assumptions if diagnostics are weak.
  - `BoolOptionWithoutMarshalling` means parsing metadata exists without automatic semantic wiring here; downstream consumers must explicitly read these flags.
  - Several options affect semantics, memory layout, stack/heap behavior, aliasing, or runtime linkage; mismatches between documented behavior and implementation would be high impact.
  - Aliases like `ffixed_line_length_VALUE` and `J -> module_dir` add compatibility but complicate audit of the canonical option path.
- **Study notes:** Read this alongside generated `Options.inc` usage and Flang driver/frontend argument consumers to see which options are fully implemented versus accepted for compatibility only.
