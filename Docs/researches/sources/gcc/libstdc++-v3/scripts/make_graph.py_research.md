# Research: sources/gcc/libstdc++-v3/scripts/make_graph.py

## Purpose
Generates SVG performance graphs for PBDS benchmark/test results from XML inputs. This is documentation tooling rather than runtime library code.

## Important APIs/data structures
- `res` is a simple container for axis labels, container ordering, descriptions, and result sets.
- `res_getter` parses the test-info XML and the per-test result XML into `res` objects.
- `image_maker` renders a `res` object to SVG using `pychart`.
- Nested helper classes `res_getter.__sorter` and `image_maker.__style_chooser` encode ranking and visual style rules.

## Control flow
- `main()` parses the test-info XML, loops over `<test>` nodes, builds a fresh `res_getter`, fetches a result set, and writes one `pbds_<test>.svg` file per test.
- `res_getter` first maps test names to source result filenames and expected container names.
- `__parse_result_sets` reads result XML, extracts labels, and collects `(x, y)` tuples per container.
- Containers are sorted by descending accumulated result totals before plotting.
- `image_maker.make` configures `pychart` theme state, axes, legend, and line plots, then writes SVG output.
- Style selection is heavily regex-driven and raises a custom `exception` for unknown container naming patterns.

## Dependencies
- Old Python 2-era modules and syntax: `Numeric`, `pychart`, `xml.dom.minidom`, `string`, and `<>`.
- Assumes a very specific PBDS XML schema for both metadata and result files.

## Integration points
- Produces documentation assets named `pbds_<test>.svg` in a caller-specified output directory.
- Consumes benchmark metadata and result XML files rather than any libstdc++ build artifact.

## Risks
- The script is effectively legacy code: Python 2 syntax and obsolete dependencies make it fragile on modern hosts.
- Visual style logic is tightly coupled to container naming conventions; new benchmark names can hard-fail rendering.
- Axis ranges and tick intervals are mostly hard-coded, so unusual result scales can render poorly.

## Test/build signals
- No listed build rule references it, suggesting ad hoc or maintainer-only use.
- Practical validation is whether SVGs are produced successfully from known PBDS XML inputs and remain readable.
