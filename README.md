# Open problems: support library

The support library of [google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures)
(`FormalConjecturesUtil`, `FormalConjecturesForMathlib`), ported to **Lean v4.34.0-rc2 and Mathlib `85e3a25`**, the
official Lean verifier's on [qedmarket](https://qedmarket.com).

[theproofnetwork/open-problems](https://github.com/theproofnetwork/open-problems) requires this package at a pinned
commit. It is a package of its own so that the verifier compiles it once into a shared build archive, as it does
Mathlib, instead of again for every challenge.

- Copied from formal-conjectures at the commit in [`upstream.json`](upstream.json), which also maps each module to its
  upstream file. Module names are unchanged.
- [`patches/`](patches/) holds the fixes that port it to Mathlib `85e3a25` (code Mathlib now has itself, a moved
  import, a proof `aesop` no longer closes).
- Written by open-problems' `scripts/import_formal_conjectures.py`; change it there, not here.

Apache-2.0, see [`LICENSES/`](LICENSES/); © The Formal Conjectures Authors (`LICENSES/formal-conjectures-AUTHORS`),
with the copyright notices of each file.
