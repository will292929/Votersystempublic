# Voter Tagging

A local browser app for processing petition sheets, tagging voter lists, and exporting clean campaign files.

## Simple Workflow

1. Open `index.html` in Chrome or Edge.
2. Open **Settings** and follow **Quick Setup**.
3. Choose the folder with petition sheet photos.
4. Choose the voter directory CSV.
5. Confirm or adjust the column mapping for first, middle, last, house number, street, city, zip, VoterID Doc, and RNC voter ID.
6. Set the default city, logged-by person, collected-by person, and appended export columns.
7. Return to **Work**, type the line details from the image, and click **Link** on the correct voter result.
8. Use **Saved Links** to load or unlink prior entries.
9. Export saved links as CSV.

## Notes For New Users

- The app runs in the browser, so it cannot silently read a folder path. Use **Choose Image Folder** and **Choose Voter CSV** at the start of a session.
- Settings, mappings, layout, and saved links are remembered in that browser.
- Large voter directories are loaded for the current browser session only. Re-select the CSV after refreshing or reopening.
- This version is intentionally local-file only: image folder plus voter CSV.
- Use the top-right **Mode** dropdown to switch between Petitions and Voter Tagging.
- Use the separate **Settings** button for setup and preferences.
- From Settings, use **Back to Petitions** or **Back to Voter Tagging**.
- Inside Settings, switch between **Petition Settings** and **Voter Tagging Settings** so each tool has its own setup area.
- The page title changes based on whether you are in Petitions, Voter Tagging, or Settings.

## Voter Tagging

The Voter Tagging view is for adding tags/notes to another CSV.

- Upload a CSV.
- Choose the name column and important fields to display: first name, last name, city, address, plus up to four extras.
- Set up to three added column headers.
- Either apply the same values to every row, or review each person one at a time.
- Build separate preset tag buttons for each added column in Settings.
- Use Bulk Tag from Voter Tagging Settings when every row should receive the same values.
- Blank Bulk Tag values leave that added column unchanged, so you can bulk-fill one column and manually fill the others.
- Remove presets with the explicit **Remove** button next to each preset.
- While reviewing, click one tag for column 1, one for column 2, and one for column 3.
- Export the tagged CSV.

## Current Notes

- Petition images can be loaded from a local folder; the app sorts image files and steps through them one at a time with Prev/Next.
- The image viewer supports previous/next, rotate, zoom, mouse wheel zoom, and drag-to-pan.
- Rotation and zoom are saved and carry to the next sheet.
- Layout settings let each browser adjust image width, voter match height, saved-link height, and the current-line form width/column wrapping.
- Search results update as you type and are capped at 25.
- Large voter directories are not saved to browser local storage; reload the CSV after refreshing or reopening the app.
- Petition line status defaults to `Signed`, with `Not Qualified` and `Needs Review` available for signatures that should be categorized but did not count.
- Exported CSV rows start with the matched voter's original directory row, then append up to six configurable campaign columns.
- Saved settings include image settings, logged-by, collected-by, source names, and appended export column definitions.
- CSV voter directories are supported now.
- Excel file selection is visible, but true `.xlsx` parsing still needs a bundled parser in the next pass.
